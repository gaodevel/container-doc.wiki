# Podmanの使用方法

## Podmanとは

Podmanは、Red Hatが開発したコンテナエンジンで、Dockerと同様にコンテナのビルド、管理、実行が可能です。
podmanは、Dockerと異なり、Rootlessコンテナに対応しています。システムの管理者権限（root）を必要とせずに、一般ユーザー権限でコンテナを実行できます。

## Podmanのインストール

EWSにはすでにPodmanがインストールされているので、インストール作業は不要です。

> [!TIP]
> Windowsで利用したい場合、Windows用のPodman CLIやDesktopというのもありますが、筆者の私見ではそれをやるくらいならWSLにPodmanを入れた方がいいです。

## Podmanの環境設定
