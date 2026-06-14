# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## プロジェクト概要

Oculus Quest コントローラーの入力状態をリアルタイムで画面表示するサンプル／診断ツール。Unity 2018.3.7f1 + Oculus Utilities SDK で構築された VR アプリケーション。

## ビルド・実行方法

このプロジェクトは **Unity Editor** を通じてのみビルド・実行できます。CLI ビルドコマンドはありません。

| 操作 | 手順 |
|------|------|
| エディタ実行 | Unity 2018.3.7f1 でプロジェクトを開き `Assets/Scenes/SampleScene.unity` をロードして Play ボタンを押す |
| Android (Quest) ビルド | File → Build Settings → Android → Build |
| PC スタンドアロンビルド | File → Build Settings → Standalone → Build |

**必須環境**
- Unity Editor 2018.3.7f1
- Android SDK（Quest 向けビルド時）
- Oculus XR パッケージ（`com.unity.xr.oculus.android` 1.36.0 / `com.unity.xr.oculus.standalone` 1.36.0）

## アーキテクチャ

### カスタムコード（唯一のプロジェクト固有スクリプト）

`Assets/Scripts/ControllerManager.cs` — MonoBehaviour として `SampleScene` 内のゲームオブジェクトにアタッチされる。毎フレーム `Update()` 内で下記 5 つのメソッドを呼び出し、5 つの `TextMesh` フィールド（`tm`〜`tm5`）に入力状態を書き出す。

| メソッド | 対象入力 | 出力先 |
|----------|---------|--------|
| `CheckInput()` | ボタン（`OVRInput.Button`） | `tm` |
| `CheckAnalog1D()` | 1D アナログ軸（トリガー・グリップ） | `tm2` |
| `CheckAnalog2D()` | 2D アナログ軸（スティック・タッチパッド） | `tm3` |
| `CheckNearTouch()` | ニアタッチ検出 | `tm4` |
| `CheckTouch()` | 静電容量タッチ | `tm5` |

各 `TextMesh` は毎フレームリセットされ、アクティブな入力のみ赤（`#ff0000`）、非アクティブは白（`#ffffff`）で表示される。

### Oculus SDK（読み取り専用・変更不可）

`Assets/Oculus/` 配下は Oculus Utilities SDK の配布物。直接変更してはならない。

- `Assets/Oculus/VR/Scripts/OVRInput.cs` — コントローラー入力の統合 API（`ControllerManager.cs` が依存するコアクラス）
- `Assets/Oculus/VR/Scripts/OVRCameraRig.cs` — VR カメラリグ
- `Assets/Oculus/Platform/` — Oculus プラットフォームサービス

### 入力 API パターン

```csharp
// ボタンの押下確認
OVRInput.Get(OVRInput.Button.One)          // bool

// 1D アナログ軸の値取得
OVRInput.Get(OVRInput.Axis1D.PrimaryIndexTrigger)  // float [0, 1]

// 2D アナログ軸の値取得
OVRInput.Get(OVRInput.Axis2D.PrimaryThumbstick)    // Vector2

// ニアタッチ・タッチ
OVRInput.Get(OVRInput.NearTouch.PrimaryIndexTrigger) // bool
OVRInput.Get(OVRInput.Touch.One)                     // bool
```

## 開発上の注意

- `Assets/Oculus/` 配下のファイルは SDK の配布物なので変更しない。機能追加は `Assets/Scripts/` に新規スクリプトを作成して行う。
- `TextMesh` の参照（`tm`〜`tm5`）は Unity Editor のインスペクタ経由で設定されている。スクリプトから `GetComponent` 等で取得する設計ではない。
- テストは Unity Editor 上でシーンを実行する手動テストのみ。自動テストフレームワークは導入されていない。
- `.gitignore` により Unity が自動生成するファイル（`Library/`、`Temp/`、`*.csproj`、`*.sln` など）はバージョン管理対象外。
