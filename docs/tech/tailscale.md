
# Tailscale

[SSH](./ssh.md)をインターネット越しに接続するために、TailscaleというVPNを使用した。
友人の勧めでこれを使い始めたが、別の友人が使っているCloudflareも気になっている。

## Install

=== "Windows"

    ```shell
    winget install Tailscale.Tailscale
    ```
    winget で得られるのは[公式](https://tailscale.com/kb/1347/installation)ではなく、バージョンも最新でない。
    ただ、アップデートすると繋げなくなったり大丈夫だったり（v1.86.2現在）

=== "Linux"

    ```shell
    curl -fsSL https://tailscale.com/install.sh | sh
    ```

## Init

アカウント作成時は2デバイス登録まで流れに従う。

それ以降は
```shell
tailscale up
```
で認証が始まる。

??? "要検証"
    ホスト側は
    ```shell
    tailscale up --advertise-routes=192.168.100.0/24
    ```
    としてからブラウザでこのSubnetをApproveする。
    と聞いたけど直接SSHするならいらないかも。

## IP

```shell
tailscale ip
```
で自分のIPを、

```shell
tailscale status
```
で他デバイスを含めたIPを確認できる。

## iOS

でもTailscaleのアプリがある。設定からVPNを許可。

Termius というSSHアプリで出先からスマホで自宅PCに入れる。
iPhoneではサイズ的に操作性が××だが、画面キーボードはちゃんと工夫されていると感じた。

## Troubleshooting

突然繋がらなくなることがある。
```
> tailscale status
# Health check:
#     - Tailscale is starting. Please wait.

unexpected state: NoState
```
`down`＆`up`やサービスの再起動でも治らない。
[Issue#15524 に対するコメント](https://github.com/tailscale/tailscale/issues/15524#issuecomment-3733254825)に従うと
```cmd
> tailscale up --unattended
Error: changing settings via 'tailscale up' requires mentioning all
non-default flags. To proceed, either re-run your command with --reset or
use the command below to explicitly mention the current value of
all non-default settings:

        tailscale up --unattended --advertise-routes=192.168.100.0/24
```
と表示されるので、またこれに従うと治った。

## Remote Desktop

遠方からTailscaleのIPでWindowsのリモートデスクトップ接続ができる。
これを介してSteam Remote Playもできるが、
`would you like to accept secure desktop input from steam?`
と表示されてプレイできないゲームもある。
その場合、リモートデスクトップでホスト側にて以下の操作を行う。
```cmd title="(管理者権限)"
query session
```
で現在のセッションIDを確認し、
```
tscon <セッションID> /dest:console
```
とする。
ここで接続が切れるがこの状態でSteam Remote Playをするとプレイできるようになっているはず。
