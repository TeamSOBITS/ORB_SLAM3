# ORB-SLAM3

[日本語](README.md) | [English](README_en.md)

## 概要

ORB-SLAM3の本体です。
[ROS 2ラッパー](https://github.com/TeamSOBITS/ORB_SLAM3_ROS2)が使う`System::GetAllMapPoints()`と`System::SaveMap()`を含みます。

<img src="Screencast%20from%202026-09-13%2016-55-33.gif" alt="ORB-SLAM3の動作例" width="600">

## 目次

- [パッケージ構成](#パッケージ構成)
- [動作環境](#動作環境)
- [インストール方法](#インストール方法)
- [参考文献](#参考文献)

### パッケージ構成

```text
ORB_SLAM3/                       # ORB-SLAM3本体のリポジトリ
├── include/                     # SLAM本体のヘッダ。System.hに公開APIを定義
├── src/                         # トラッキング・マッピングなどの実装
├── Thirdparty/                  # DBoW2、g2o、Sophus
├── Vocabulary/                  # ORBボキャブラリの圧縮ファイル
├── Examples/                    # カメラ方式・データセット別の実行例と設定
├── Examples_old/                # 旧版の実行例
├── evaluation/                  # 軌跡評価用のデータとスクリプト
├── CMakeLists.txt               # 本体のビルド設定
└── build.sh                     # 本体・Thirdpartyのビルドとボキャブラリ展開
```

ビルド後に`build/`、`lib/libORB_SLAM3.so`、`Vocabulary/ORBvoc.txt`が生成されます。

## 動作環境

| 項目 | 環境 |
| --- | --- |
| OS | Ubuntu 22.04(Jammy Jellyfish) |
| ビルドに必要なライブラリ | OpenCV 4.2以降、Eigen3 3.1以降、Pangolin |

## インストール方法

先に[ORB-SLAM3の依存ライブラリ](https://github.com/UZ-SLAMLab/ORB_SLAM3#1-prerequisites)を用意します。

ホームディレクトリへ移動します。

```bash
cd ~
```

本体の`main`ブランチを取得します。

```sh
git clone -b main https://github.com/TeamSOBITS/ORB_SLAM3.git
```

本体のディレクトリへ移動します。

```sh
cd ORB_SLAM3
```

本体をビルドします。

```sh
./build.sh
```

`build.sh`は本体をビルドし、Vocabularyを展開します。完了後に`lib/libORB_SLAM3.so`を確認します。

ROS 2ラッパーの導入と起動方法は[ORB_SLAM3_ROS2のREADME](https://github.com/TeamSOBITS/ORB_SLAM3_ROS2#readme)を参照してください。

## 参考文献

- 元リポジトリ：[UZ-SLAMLab/ORB_SLAM3](https://github.com/UZ-SLAMLab/ORB_SLAM3.git)
