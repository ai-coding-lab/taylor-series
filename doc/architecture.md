# Taylor Series Visualizer - アーキテクチャドキュメント

## ディレクトリ構成

```
taylor-series/
├── PROMPT.md           # 要求仕様
├── README.md           # プロジェクト概要
├── CONVERSATION.md     # 対話ログ
├── Dockerfile          # コンテナイメージ定義
├── docker-compose.yml  # コンテナ実行設定
├── .gitignore          # 除外ファイル設定
├── doc/                # ドキュメント
│   └── architecture.md # 本ドキュメント
└── src/                # ソースコード
    ├── index.html      # メインアプリケーション
    └── summary.html    # プロンプト要約ページ
```

## 使用ライブラリ一覧

| ライブラリ | バージョン | 用途 |
|-----------|-----------|------|
| KaTeX | 0.16.9 | 数式レンダリング（CDN） |
| Nginx | alpine | 静的ファイル配信 |

その他はバニラJS（Canvas 2D API使用）で実装。

## コンテナレベルのデータフロー

```mermaid
flowchart LR
    subgraph Browser["ブラウザ"]
        App["index.html\n(Canvas + JS)"]
    end

    subgraph Docker["Docker Container"]
        Nginx["Nginx\n:80"]
    end

    subgraph CDN["CDN"]
        KaTeX["KaTeX\n(jsdelivr)"]
    end

    Browser -->|"HTTP :8888"| Nginx
    Browser -->|"HTTPS"| KaTeX
    Nginx -->|"静的ファイル"| Browser
    KaTeX -->|"CSS + JS"| Browser
```

## モジュールレベルのデータフロー

```mermaid
flowchart TB
    subgraph UI["UI Components"]
        FuncSelect["Function Select"]
        TermsSlider["Terms Slider"]
        CenterSlider["Center Slider"]
        Buttons["Buttons\n(Animate, Show Terms)"]
        Checkboxes["Checkboxes\n(Error, Convergence)"]
    end

    subgraph State["Application State"]
        AppState["state = {\n  func, n, center,\n  showTerms, showError,\n  showConvergence\n}"]
    end

    subgraph Math["Math Engine"]
        TaylorCalc["Taylor Coefficients\n(taylorCoefficients)"]
        Approx["Taylor Approximation\n(taylorApprox)"]
        Original["Original Functions\n(originalFunctions)"]
    end

    subgraph Render["Rendering"]
        Canvas["Canvas 2D"]
        Formula["KaTeX Formula"]
        Info["Info Panel"]
    end

    UI --> AppState
    AppState --> Math
    Math --> Render
    AppState --> Render
```

## 処理シーケンス

```mermaid
sequenceDiagram
    participant User
    participant UI
    participant State
    participant Math
    participant Canvas
    participant KaTeX

    User->>UI: スライダー操作
    UI->>State: 状態更新
    State->>Math: 係数計算依頼
    Math-->>State: Taylor係数
    State->>Canvas: 描画依頼
    Canvas->>Canvas: グリッド描画
    Canvas->>Canvas: 元関数描画
    Canvas->>Canvas: 近似曲線描画
    State->>KaTeX: 数式更新
    KaTeX-->>User: 数式表示
```

## 状態遷移図

```mermaid
stateDiagram-v2
    [*] --> Idle: 初期化完了

    Idle --> Rendering: UI操作
    Rendering --> Idle: 描画完了

    Idle --> Animating: Animate押下
    Animating --> Animating: 次の項を追加
    Animating --> Idle: 全項追加完了

    state Rendering {
        [*] --> ClearCanvas
        ClearCanvas --> DrawGrid
        DrawGrid --> DrawConvergence: showConvergence=true
        DrawGrid --> DrawCenter: showConvergence=false
        DrawConvergence --> DrawCenter
        DrawCenter --> DrawOriginal
        DrawOriginal --> DrawTerms: showTerms=true
        DrawOriginal --> DrawApprox: showTerms=false
        DrawTerms --> DrawApprox
        DrawApprox --> DrawError: showError=true
        DrawApprox --> UpdateFormula: showError=false
        DrawError --> UpdateFormula
        UpdateFormula --> [*]
    }
```

## Taylor展開の計算

各関数のマクローリン展開（a=0）：

| 関数 | 展開式 |
|------|--------|
| sin(x) | x - x³/3! + x⁵/5! - x⁷/7! + ... |
| cos(x) | 1 - x²/2! + x⁴/4! - x⁶/6! + ... |
| e^x | 1 + x + x²/2! + x³/3! + ... |
| ln(1+x) | x - x²/2 + x³/3 - x⁴/4 + ... |
| 1/(1-x) | 1 + x + x² + x³ + ... |
| arctan(x) | x - x³/3 + x⁵/5 - x⁷/7 + ... |

一般形（中心 a での展開）:

```
f(x) = Σ f⁽ⁿ⁾(a)/n! × (x-a)ⁿ
```

## 収束半径

| 関数 | 収束半径 |
|------|----------|
| sin(x) | ∞ |
| cos(x) | ∞ |
| e^x | ∞ |
| ln(1+x) | 1（中心0の場合） |
| 1/(1-x) | |1-a|（中心aの場合） |
| arctan(x) | 1（中心0の場合） |
