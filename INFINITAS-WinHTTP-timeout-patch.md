# INFINITAS WinHTTP timeout patch

## 概要

INFINITASの失敗runでは、response byteを受信しないままWineのWinHTTPがresponse header待機を約21秒で打ち切り、`ERROR_WINHTTP_TIMEOUT` を返した。このpatchは、その21秒fallbackをWindows 11で観測したtimeout stateと実効挙動へ置き換える。patch適用後のINFINITAS runtime改善は、build検証とは別に確認する必要がある。

このpatchは、21秒の定数を単純に90秒へ置き換えるものではない。Windows 11 build 26200で観測した次の2種類の状態を分離し、query結果と実際のheader read timeoutをそれぞれnative挙動へ合わせる。

- `WINHTTP_OPTION_RECEIVE_RESPONSE_TIMEOUT` が未設定である
- applicationが同optionを明示設定した

実装は次の2 patchからなる。

1. [`0057a-winhttp-match-receive-response-timeout-option-state.patch`](https://github.com/atty303/proton-ge-custom/blob/bdd67cf7a7406328b65e23cabe27bba336a1f331/patches/ge-video-rework/0057a-winhttp-match-receive-response-timeout-option-state.patch)
2. [`0057b-winhttp-use-effective-response-header-timeout.patch`](https://github.com/atty303/proton-ge-custom/blob/bdd67cf7a7406328b65e23cabe27bba336a1f331/patches/ge-video-rework/0057b-winhttp-use-effective-response-header-timeout.patch)

導入commitは [`bdd67cf7a7406328b65e23cabe27bba336a1f331`](https://github.com/atty303/proton-ge-custom/commit/bdd67cf7a7406328b65e23cabe27bba336a1f331) (`fix: reimplement WinHTTP response timeout handling`)。

## Windows 11で観測したcontract

### Default

| Option | Query結果 |
| --- | ---: |
| `WINHTTP_OPTION_RECEIVE_TIMEOUT` | 30,000 ms |
| `WINHTTP_OPTION_RECEIVE_RESPONSE_TIMEOUT` | 90,000 ms |

ただし、defaultのresponse query値が90秒であることは、response header待機で常に90秒を使うという意味ではない。response timeoutが未設定の場合、header readには通常のreceive timeoutが使われる。default 30秒/90秒では、無応答時に実測約32秒でtimeoutした。

### Setterの正規化

明示的にresponse timeoutを設定すると、保存される値は現在のreceive timeoutを下回らない。

```text
set_response(requested):
    response = max_timeout(requested, receive)
    response_set = true
```

receive timeoutを変更した場合、responseが明示設定済みなら新しいreceive timeoutまで引き上げる。receive timeoutを小さくしても、既存response timeoutは小さくしない。

```text
set_receive(requested):
    receive = requested
    if response_set:
        response = max_timeout(response, receive)
```

`INFINITE` (`0xffffffff`) は明示的に設定可能な値なので、未設定を表すsentinelとして兼用できない。通常のsigned比較にも流さず、`DWORD`の特殊値として保持する。

代表的なquery結果は次のとおり。

| 操作 | Receive | Receive-response |
| --- | ---: | ---: |
| default | 30,000 | 90,000 |
| response = 0 | 30,000 | 30,000 |
| response = 1,000 | 30,000 | 30,000 |
| receive = 2,000 | 2,000 | 90,000 |
| receive = 2,000; response = 3,000 | 2,000 | 3,000 |
| receive = 4,000; response = 3,000 | 4,000 | 4,000 |
| response = 3,000; receive = 4,000 | 4,000 | 4,000 |
| receive = 120,000 | 120,000 | 120,000 |
| receive = 0 | 0 | 90,000 |
| receive = `INFINITE` | `INFINITE` | `INFINITE` |
| response = `INFINITE` | 30,000 | `INFINITE` |

sessionとrequestには同じ規則を適用する。request作成時にはsessionのreceive値、response値、および明示設定済みstateをsnapshotとしてcopyする。request作成後にsessionを変更しても、既存requestへは伝播しない。

### Response header待機

header readに設定するtimeoutは次の規則で選ぶ。

```text
header_receive_timeout(request):
    if response_set:
        return normalized_response_timeout
    return receive_timeout
```

したがって、default 30秒/90秒ではheader read timeoutは30秒となる。一方、receive 2秒、明示response 5秒なら5秒を使う。

このtimeoutは「request開始から全headersを受信するまで」の絶対deadlineではない。`read_reply()` 内の個々のsocket readに適用されるinactivity timeoutであり、timeoutより短い間隔でheader dataが届き続ければ、全体ではtimeout値を超えても成功できる。

Microsoft Learnはreceive-response timeoutを全response headersを待つtimeoutとして説明しているが、絶対deadlineとしての解釈は今回のnative観測とは一致しなかった。参考: [WINHTTP_OPTION_RECEIVE_RESPONSE_TIMEOUT](https://learn.microsoft.com/en-us/windows/win32/winhttp/option-flags#winhttp_option_receive_response_timeout)

## Wine実装

### Patch 1: option state

`session` と `request` に次のstateを持たせる。

```c
DWORD receive_response_timeout;
BOOL receive_response_timeout_set;
```

`session.c` のhelperをsession/requestの両経路から利用し、次を一箇所で管理する。

- 未設定時のquery値: `max_timeout(90000, receive_timeout)`
- 明示response setterのclamp
- receive setterによる明示response値の引き上げ
- `INFINITE`の保持
- request作成時のstate snapshot
- `WinHttpSetTimeouts()` 経由のreceive変更

### Patch 2: effective header timeout

`request.c` にあった非公開の21秒fallback `ACTUAL_DEFAULT_RECEIVE_RESPONSE_TIMEOUT` を削除し、明示stateを参照する `request_header_receive_timeout()` に置き換える。

このselectorを次のresponse header経路へ適用する。

- request bodyを送らず `WinHttpSendRequest()` 内でresponseを読む経路
- `WinHttpReceiveResponse()` からresponseを読む経路
- HTTPS proxyのCONNECT reply

connection作成時およびkeep-alive connection再利用時の通常receive timeoutは、response optionではなく `receive_timeout` にする。header受信後も既存設計どおり通常receive timeoutへ戻す。

さらに `read_reply()` がheader read中の `ERROR_WINHTTP_TIMEOUT` を呼び出し側へ返すようにする。これがないとsocket timeoutが発生しても上位のWinHTTP APIへ正しく伝播しない。

## winetest

`dlls/winhttp/tests/winhttp.c` に次のtestを追加する。

### Option state

- default値
- session/request双方のsetter matrix
- setter順序の違い
- `0`、receive未満の値、120秒、`INFINITE`
- request作成時のsnapshot継承
- request作成後のsession変更が既存requestへ伝播しないこと

古いWindowsがdefault response queryとして `~0u` を返す既存挙動は、product codeでOS分岐せず、native test側だけ `broken()` として許容する。

### Loopback header scheduling

loopback serverを使い、経過時間そのものではなくclient/server eventの順序と結果を検証する。

- implicit response timeout: receive 1秒、server delay 5秒 → `ERROR_WINHTTP_TIMEOUT`
- explicit short timeout: receive 0.5秒、response 1秒、server delay 5秒 → timeout
- partial header stall: header途中でresponse timeoutより長く停止 → timeout
- explicit long timeout: response 8秒、server delay 5秒 → success
- progressive headers: 0.6秒間隔で5 byte、response 1秒 → 全体が1秒を超えてもsuccess

## 非目標

- 21秒を90秒へ置換するだけのworkaround
- Windowsのtimer粒度や約0.5–2秒の猶予を厳密に再現すること
- WinHTTP全体のtimeout処理のrefactor
- WinINetなど他のHTTP stackへの展開
- Windows build番号によるproduct codeの分岐
- INFINITASのprocess名やapplication固有条件による例外
- request開始時刻を基準にした絶対response deadlineの追加

## Buildと検証

このrepositoryでは、patch fileを置くだけではWine sourceへ反映されない。cleanなsubmoduleからbuildする場合は、先に `patches/protonprep-valve-staging.sh` を実行する。

> **警告:** patch-prepは `wine`、`dxvk`、`vkd3d-proton`、`dxvk-nvapi`、`protonfixes`、`wineopenxr` などで `git reset --hard` と `git clean -xdf` を実行する。対象submoduleの未commit変更だけでなく、未追跡・ignored fileも削除するため、保持したい作業は事前にcommitまたは別の場所へ退避する。

scriptは `patch` とAutoconf toolsを必要とするため、hostに無い場合はrepositoryのSteam Runtime build container内で実行する。また、個別commandが失敗してもscript全体がexit 0になる場合がある。exit statusだけで成功と判断せず、出力中の `command not found`、`FAILED`、`error` と、生成された `*.rej` を確認する。

SELinux環境でPodmanを使う場合は、configure時に `--relabel-volumes` を付ける。以下はrepository rootから開始し、既存objectを再利用しない新しいbuild directoryを使用する例である。同名directoryがすでに存在する場合は、削除せず別の新しいbuild名を選ぶ。

```sh
./patches/protonprep-valve-staging.sh
```

```sh
mkdir -p build/build-GE-Proton11-6-winhttp
```

```sh
cd build/build-GE-Proton11-6-winhttp
```

```sh
../../configure.sh --container-engine=podman --relabel-volumes --build-name=GE-Proton11-6-winhttp
```

```sh
make redist
```

2026-08-30の導入時には次を確認した。

- 0057a → 0057b の順でpatchが適用できる
- `make redist` が成功する
- i386とx86-64の `request.o` および `winhttp.dll` が再生成される
- redist内にPE32/i386とPE32+/x86-64の `winhttp.dll` が含まれる
- 生成tarballのSHA-512検証が成功する

このbuildではWineを `--disable-tests` でconfigureしているため、追加したwinetestのruntime実行はこの確認には含まれない。full redist buildはcompile/linkと配布物構成の確認であり、native timeout behaviorのE2E確認とは区別する。

この時点で未実行のruntime検証は次のとおり。

- 追加したWine winetestの実行
- patch適用後のINFINITAS実機run
- 21秒を超えてからresponseが到着するscheduleでの成功確認

patch-prep後にWine submoduleをcleanへ戻した場合、次回build前にpatch-prepを再実行する必要がある。古い `src-wine` やobjectを再利用していないことは、build logの `syncing wine... done, dirty` と対象objectの更新時刻で確認できる。

## Rebase checklist

Wine更新時には次を順に確認する。

1. 0057a、0057bをこの順でfuzzなしに適用する。
2. upstreamのdefault response timeoutと関連fieldの型を確認する。
3. session/requestのquery、setter、`WinHttpSetTimeouts()`、request snapshotを監査する。
4. `read_reply()` を呼ぶ通常response、bodyなし送信、proxy CONNECT、redirect/retry、keep-alive再利用経路を監査する。
5. header受信後に通常receive timeoutへ戻ることを確認する。
6. option matrix、snapshot、loopback scheduling testをbuild/runする。
7. i386/x86-64を含むfull redistをclean sourceからbuildする。

単なる「INFINITASでtimeoutしなくなった」という結果だけでは、default query、explicit state、setter normalization、per-read timeoutのcontractを保持できたとは判断しない。
