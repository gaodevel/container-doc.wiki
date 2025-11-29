# windowsでの利用方法

## WSL(Windows Subsystem for Linux)

### WSLのインストール

> [!NOTE]
> PowerShell を起動して、"wsl --version" を実行してみてください。
> 成功したら、WSLはすでにインストールされています。

<br>

> [!TIP]
> もしかしたら、「Windowsの機能の有効かまたは無効化」で「Virtual Machine Platform」を有効にする必要があるかもしれません。

WSLをインストールします。
[GitHubのMicrosortのWSLのリポジトリ](https://github.com/microsoft/WSL/releases) からインストーラーをダウンロードしてインストールします。

### ディストロのインストール

好みのディストロのWSL用イメージファイルをダウンロードします。
ファイルの拡張子は.wslです。

- [Ubuntu](https://cdimages.ubuntu.com/ubuntu-wsl/noble/daily-live/current/)
- [AlmaLinux](https://github.com/AlmaLinux/wsl-images/releases)

PowerShellで以下のコマンドを実行してディストロをインストールします。

```PowerShell
wsl --install --from-file `ダウンロードしたファイルのパス` 
--name `ディストロの識別名、ubuntu24とかalmaとか好きな名前でよい`
--location `ディストロが使用する仮想ハードディスクの保存ディレクトリ`
--version 2 
```

> [!CAUTION]
> 調子に乗ってLinuxにいろいろなツールをインストールすると、知らぬ間に仮想ハードディスクの容量が大きくなっている場合があります。
> 仮想ハードディスクの保存場所はDドライブにしておくといいでしょう。
> また、`--vhd-size`を指定して仮想ハードディスクのサイズを指定することができます。
> ミニマルな使い方をするなら、`--vhd-size 20GB`か`--vhd-size 40GB`で足りると思います。

### ディストロの実行

PowerShellで以下のコマンドを実行するとLinux環境が立ち上がります。

```PowerShell
wsl --distribution `ディストロの識別名`
```

デフォルトのディストロなら、

```PowerShell
wsl
```
