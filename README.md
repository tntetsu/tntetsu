## Visualizers — see your program run, step by step

Web apps that show how a program runs, for people learning to program.
Write or pick a program, run it, and step through it forward and backward in 12 views:
variables, control flow, call stack, expression evaluation, heatmap, substitution,
arrays, execution trace, call tree, lifetime, memory, and objects.
Everything runs in the browser; nothing to install.

| Language | Try it | Source |
|---|---|---|
| JavaScript | [JSVisualizer](https://tntetsu.github.io/JSVisualizer/) | [tntetsu/JSVisualizer](https://github.com/tntetsu/JSVisualizer) |
| Python | [PyVisualizer](https://tntetsu.github.io/PyVisualizer/) | [tntetsu/PyVisualizer](https://github.com/tntetsu/PyVisualizer) |
| Java | [JavaVisualizer](https://tntetsu.github.io/JavaVisualizer/) | [tntetsu/JavaVisualizer](https://github.com/tntetsu/JavaVisualizer) |
| C / C++ | [CppVisualizer](https://tntetsu.github.io/CppVisualizer/) | [tntetsu/CppVisualizer](https://github.com/tntetsu/CppVisualizer) |
| Go | [GoVisualizer](https://tntetsu.github.io/GoVisualizer/) | [tntetsu/GoVisualizer](https://github.com/tntetsu/GoVisualizer) |
| Rust | [RsVisualizer](https://tntetsu.github.io/RsVisualizer/) | [tntetsu/RsVisualizer](https://github.com/tntetsu/RsVisualizer) (built site) |

## Interpreters

The interpreters inside the Visualizers, usable on their own: run a program from the command line,
or embed one in your own app and get the execution trace, step by step.

| Language | Try it | Source |
|---|---|---|
| JavaScript | [JSInterpreter](https://tntetsu.github.io/JSInterpreter/) | [tntetsu/JSInterpreter](https://github.com/tntetsu/JSInterpreter) |
| Python | [py-interpreter (example)](https://tntetsu.github.io/PyVisualizer/lib/example.html) | [Docs](https://github.com/tntetsu/PyVisualizer/blob/main/docs/library.en.md) · [tntetsu/PyVisualizer](https://github.com/tntetsu/PyVisualizer) |
| Java | [java-interpreter (example)](https://tntetsu.github.io/JavaVisualizer/lib/example.html) | [Docs](https://github.com/tntetsu/JavaVisualizer/blob/main/docs/library.en.md) · [tntetsu/JavaVisualizer](https://github.com/tntetsu/JavaVisualizer) |
| C / C++ | [c-interpreter / cpp-interpreter (example)](https://tntetsu.github.io/CppVisualizer/lib/example.html) | [Docs](https://github.com/tntetsu/CppVisualizer/blob/main/docs/library.en.md) · [tntetsu/CppVisualizer](https://github.com/tntetsu/CppVisualizer) |
| Go | [go-interpreter (example)](https://tntetsu.github.io/GoVisualizer/lib/example.html) | [Docs](https://github.com/tntetsu/GoVisualizer/blob/main/docs/library.en.md) · [tntetsu/GoVisualizer](https://github.com/tntetsu/GoVisualizer) |
| Rust | [rs-interpreter (example)](https://tntetsu.github.io/RsVisualizer/lib/example.html) | [Docs](https://github.com/tntetsu/RsVisualizer/blob/main/lib/library.en.md) · [tntetsu/RsVisualizer](https://github.com/tntetsu/RsVisualizer) |

## Articles

| Series | English (dev.to) | 日本語 (Qiita) |
|---|---|---|
| **Seeing Code Run with JSVisualizer** — one view per article | [Part 0: Meet JSVisualizer](https://dev.to/tntetsu/see-your-javascript-run-12-different-ways-meet-jsvisualizer-and-how-it-differs-from-python-tutor-1kk5) | [JSVisualizer で見るプログラムの動き 第0回](https://qiita.com/tntetsu/items/ec78facbf92f4d6f9b7a) |
| **Agentic Coding** — building these tools without writing a line of code | [Part 1: The basic loop](https://dev.to/tntetsu/five-months-without-writing-a-line-of-code-the-basic-loop-of-agentic-coding-4akd) | [第1回：Agentic Coding の基本ループ](https://qiita.com/tntetsu/items/ecdbcafdfb553224dbda) |

All articles: [dev.to/tntetsu](https://dev.to/tntetsu) · [qiita.com/tntetsu](https://qiita.com/tntetsu)

---

### 日本語

プログラミングを学ぶ人のための、プログラムの動きを見せる Web アプリです。
プログラムを書くか選んで実行し、前にも後ろにも1ステップずつ進めながら、12種類のビュー
（変数・制御フロー・コールスタック・式の評価・ヒートマップ・置換・配列・実行トレース・
呼び出しツリー・ライフタイム・メモリ・オブジェクト）で見られます。ブラウザだけで動き、
インストールは要りません。言語ごとのリンクは上の表を見てください。

Visualizer の中で動いているインタープリターは、単体でも使えます（上の Interpreters の表）。
コマンドラインでプログラムを実行したり、自分のアプリに組み込んで、実行の過程（トレース）を
1ステップずつ受け取ったりできます。
