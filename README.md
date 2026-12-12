# ORB-SLAM3

[日本語](README.md) | [English](README_en.md)

## 概要

ORB-SLAM3の本体です。
ROS 2ラッパー[ORB_SLAM3_ROS2](https://github.com/TeamSOBITS/ORB_SLAM_ROS2)で使用する`System::GetAllMapPoints()`と`System::SaveMap()`を含みます。

## 目次

- [パッケージ構成](#パッケージ構成)
- [動作環境](#動作環境)
- [セットアップ](#セットアップ)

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

## セットアップ

元の[ORB-SLAM3の依存ライブラリ](https://github.com/UZ-SLAMLab/ORB_SLAM3#1-prerequisites)を用意してから、このリポジトリの`main`ブランチを取得します。

colcon_wsの外に移動
```bash
cd ~
```
パッケージをクローンする
```sh
git clone -b main https://github.com/TeamSOBITS/ORB_SLAM3.git
```
パッケージ内に移動
```sh
cd ORB_SLAM3
```
ビルドを行う
```sh
./build.sh
```

`build.sh`はThirdpartyライブラリとORB-SLAM3本体をビルドし、`Vocabulary/ORBvoc.txt`を展開します。完了後、`lib/libORB_SLAM3.so`があることを確認してください。

ROS 2ラッパーの導入と起動方法は[ORB_SLAM3_ROS2のREADME](https://github.com/TeamSOBITS/ORB_SLAM_ROS2#readme)を参照してください。
