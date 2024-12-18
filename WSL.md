# WSLで複数の仮想環境を構築する方法

## WSLのimageのexportとimport

下記の手順に従う。
https://zenn.dev/sakky4869/articles/2b9f155f341001

```
wsl --export Ubuntu-24.04-LTS ubuntu-22.04_tf_nightly_2.18.0.dev20240811.tar
wsl --import Ubuntu-24.04-LTS-Copied Ubuntu-24.04-LTS-Copied　ubuntu-22.04_tf_nightly_2.18.0.dev20240811.tar
```

## コピーしたVMの起動方法

tf-nightly_2.18.0.dev20240811が入っているWSLの起動方法

```
wsl -d Ubuntu-24.04-LTS-Copied -u kyakuno
```

## モデルエクスポート

```
```
