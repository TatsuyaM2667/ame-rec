# ame-rec

Wayland screen recorder to video or GIF (ext-image-copy-capture-v1).

画面を動画に録る小さなコマンド(wf-recorder の代わり)。

- 動くところ: Linux・FreeBSD の Wayland。要るプロトコル: ext-foreign-toplevel-list-v1 ext-image-capture-source-v1 ext-image-copy-capture-v1
- 1 つのことだけをして、標準入出力でやりとりします(Unix の考え方)。どのデスクトップ・スクリプト・バーからも使えます。[SeoritsuOS](https://github.com/TatsuyaM2667/SeoritsuOS)(旧名 ame-shell)から切り出したもので、SeoritsuOS は要りません。

## 使い方

```text
ame-rec: 画面を動画に録る(wf-recorder の代わり)。

  ame-rec -f 保存先.mp4 [-g "x,y wxh"] [-o 出力の名前] [-r 1 秒のコマ数] [--no-audio] [--cpu]
  ame-rec -f 保存先.gif [-g "x,y wxh"]   GIF で(音なし。15 コマ/秒、その動画だけの 256 色)
    -g は録る範囲(撮った画素の座標。slurp・wf-recorder と同じ書き方)

撮るのは自分(ext-image-copy-capture-v1。画面が変わったときだけ 1 コマ)、動画にするのは ffmpeg(標準入力に生の画素を流す)。
音は既定の出力で鳴っている音(PulseAudio の口の @DEFAULT_MONITOR@)。
変換は GPU(VAAPI の h264)を先に試し、使えなければ CPU(libx264)。--cpu で初めから CPU。
止めるのは SIGINT / SIGTERM(ffmpeg に終わりを伝え、ファイルを閉じてから終わる)。
終了コード: 0 保存した / 1 画面につながらない・撮れない・ffmpeg が無い / 2 使い方の誤り
```

## 入れ方

Arch Linux(AUR):

```sh
yay -S ame-rec-git
```

ほかの OS(ソースから):

```sh
git clone https://github.com/TatsuyaM2667/ame-rec.git && cd ame-rec
zig build -Doptimize=ReleaseSafe   # zig-out/bin/ame-rec
zig build test
zig build -Doptimize=ReleaseSafe --prefix ~/.local   # ~/.local/bin に入れる
```

- 作るのに要るもの: Zig 0.13
- 開発用のパッケージ: Debian・Ubuntu: libwayland-dev pkgconf / Fedora: wayland-devel / Alpine: wayland-dev pkgconf / FreeBSD: wayland pkgconf
- 実行に要るもの: `ffmpeg`

## 部品として組み込む

コマンドとして呼ぶほかに、Zig 0.13 のプロジェクトの依存に入れて、一緒に作れます。

```sh
zig fetch --save git+https://github.com/TatsuyaM2667/ame-rec
```

```zig
const dep = b.dependency("ame-rec", .{ .target = target, .optimize = optimize });
b.installArtifact(dep.artifact("ame-rec")); // コマンドを自分のものと一緒に入れる
```

## このリポジトリについて

正本は SeoritsuOS の `src/cmd/ame-rec.zig` です。このリポジトリは `scripts/split-repos.sh` が生成して同期しています。直したいところがあれば SeoritsuOS の方へお願いします。

ライセンス: GPL-3.0(SeoritsuOS と同じ)
