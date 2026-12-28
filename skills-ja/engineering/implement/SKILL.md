---
name: implement
description: "spec や ticket 群にもとづいて作業を実装する。Implement a piece of work based on a spec or set of tickets. 日本語トリガー例 / \"これを実装して\" \"spec から実装\" \"ticket を実装\" / English / \"implement this\" \"build from tickets\""
disable-model-invocation: true
---

ユーザーが spec または ticket 群で説明した作業を実装する。

ユーザーが ticket の参照を渡したら、issue tracker からその ticket（と、あればその spec）を取得し、始める前にそのタイトルを示せ。参照が曖昧なら尋ねろ。

振る舞いを変える前に、Skill tool を "tdd" で呼ぶ。

typecheck をこまめに実行し、単一の test ファイルもこまめに実行し、full test suite は最後に一度だけ実行する。

完了したら、作業を current branch に commit する。

そのあと、Skill tool を "code-review" で呼んで、このセッションで行ったすべての commit をレビューする。修正はその上に commit する。
