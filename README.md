# Taylor Series Visualizer

A web application that visualizes Taylor series expansion, demonstrating how polynomial approximations become more accurate as more terms are added.

テイラー展開による関数の多項式近似を可視化し、項を増やすほど近似が精密になる様子を体感できるWebアプリ。

## Quick Start

```bash
docker compose up -d
```

Access: http://localhost:8888

## Features

- **Function Selection**: sin(x), cos(x), e^x, ln(1+x), 1/(1-x), arctan(x)
- **Term Count Adjustment**: Slider to adjust terms (1-20) with real-time updates
- **Formula Display**: Current polynomial shown with KaTeX
- **Animation**: Watch terms being added one by one
- **Error Visualization**: Toggle to show approximation error
- **Expansion Center**: Adjust the center point (a) of the expansion
- **Individual Terms**: View contribution of each term separately
- **Convergence Radius**: Visual indication of convergence region

## Controls

| Control | Description |
|---------|-------------|
| Function | Select the function to approximate |
| Terms (n) | Number of terms in the Taylor series (1-20) |
| Center (a) | Expansion center point (-3 to 3) |
| Animate | Animate adding terms one by one |
| Show Terms | Display individual term contributions |
| Show Error | Display approximation error |
| Convergence | Show convergence radius region |

## Technology Stack

- Vanilla JavaScript
- Canvas 2D API
- KaTeX (CDN)
- Docker + Nginx
