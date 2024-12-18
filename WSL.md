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
wsl -d Ubuntu-22.04-Copied -u kyakuno
```

## モデルエクスポート

```
cd /mnt/c/Users/kyakuno/Desktop/segment-anything-2/
python3 export_image_predictor.py --image_size 512 --framework tflite
```
