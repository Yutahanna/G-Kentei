# G検定学習アプリ 独立再構築用設計図

作成日: 2026-11-30

## 0. この文書の位置づけ・前提

この文書は、**本リポジトリ（G-Kentei）へのアクセス権を持たない第三者が、Claude CodeやCodexなど
任意のAIコーディングエージェントを使って、独立したインフラ上に同等の基本機能を持つアプリを
再構築するための仕様書**です。

- 本リポジトリの`docs/phase0-design.md`等が「このプロジェクトで何を決めたかの経緯の記録」である
  のに対し、この文書は「ゼロから同じものを作るための前向きの仕様」として書き起こしています。
- 使用するAIモデル（Claude・GPT系など）が変わっても、この文書と、別途渡される設問データ
  一式（`questions/`・`materials/`・`content/`、現在632問）があれば、基本機能は同等になることを
  意図しています。
- アーキテクチャ・アルゴリズムは「こう設計した」という説明だけでなく、再現性を重視して該当する
  実際のソースコードをそのまま掲載している箇所があります（SRS・模試出題配分・ドリル優先度選択
  など、挙動の細部が品質に直結する部分）。コピーしてそのまま使っても構いませんし、別言語・
  別構成に書き直しても構いません。
- 独立性（インフラ・アカウントを一切共有しない）を前提にしているため、Cloudflareアカウントや
  GitHubリポジトリそのものではなく、この文書とデータ一式だけを渡す運用を想定しています。

## 1. アプリの目的

G検定（JDLA ジェネラリスト検定）の正式な学習テキストに準拠した、個人学習用の非公開Webアプリ。
一般公開はせず、認証された特定の利用者のみが使う。主要機能は次の5つ。

1. 教材閲覧（章別Markdownベースの学習テキスト）
2. 章別ドリル（弱点優先で出題する反復練習）
3. 復習（SRSに基づく期限到来・誤答・ブックマークの横断復習）
4. 模擬試験（教材の分量に基づく配分で出題、時間制限あり）
5. ダッシュボード・弱点分析（章別・難易度別の正答率集計）

## 2. 全体アーキテクチャ

- **フロントエンドのみのSPA**（サーバーサイドのアプリケーションロジックは無い）。
- React 19 + TypeScript（strict）+ Vite + react-router-dom（`BrowserRouter`）。
- 状態管理: Zustand（セッション中のみの一時状態：ドリル・模試・復習の進行状態）。
- 永続化: ブラウザの**IndexedDB**（`idb`パッケージ経由）。サーバー側にユーザーデータを保存する
  仕組みは一切持たない。学習履歴は各利用者のブラウザ内だけに存在する。
- バリデーション: Zod（データスキーマの実行時検証、ビルド時の設問データ検証スクリプトにも使用）。
- PWA対応: `vite-plugin-pwa`（Service Workerによるオフラインキャッシュ、ホーム画面への追加）。
- 教材・設問データは**ビルド時にJSへ静的バンドル**される（実行時のAPI呼び出し・fetchは無い）。
  これにより「サーバーを持たない」「完全オフラインで動く」が両立する。
- ホスティング: 静的ファイルホスティング（Cloudflare Pagesを採用。Netlify/Vercel/GitHub Pages
  等でも原理上は代替可能。ただし認証つきで配信したいならGitHub Pagesは不向き＝後述）。
- 認証: ホスティングのエッジ層でドメイン全体を保護する方式（Cloudflare Access等）。**アプリ自身は
  ログイン状態を一切意識しない**。認証とアプリケーションロジックは完全に分離する設計。

### なぜこの構成か

- 利用者は少数（本人・家族・社内の特定の数名）。複数利用者間でのデータ同期・共有は要件に
  含まれない。サーバー側にデータベースを持たない設計にすることで、インフラコストと運用の手間を
  最小化しつつ、「運営者（開発者）が利用者の学習データを閲覧できない」というプライバシー特性を
  自然に得られる。
- 認証をインフラ層（エッジ）に寄せることで、アプリ自体にログイン画面・パスワード管理・
  セッション管理のコードを一切書かずに済む。

## 3. ディレクトリ構成（本家リポジトリの構成。そのまま踏襲することを推奨）

```text
materials/          教材Markdown（正本）。章別ファイルと全文版、補遺
  chapters/         章別Markdown（00_表紙・概要.md 〜 14_付録A_理解確認チェック.md）
  supplements/      公式テキスト本文にない周辺知識の補遺Markdown（用語確認・計算問題の出典）
  INDEX.md          章別ファイルの一覧と読み込み順
  G検定_学習テキスト_Rev0.md   全文版（章別と内容が食い違う場合の照合用）
content/            materialsから生成する構造化JSON（自動生成物、直接編集しない）
  chapters/chNN.json
  manifest.json
questions/          設問データ（人がレビューする対象）
  chNN/
    basic.json
    standard.json
    advanced.json
scripts/            教材→content変換、設問データ検証等のビルド・検証スクリプト
src/
  app/              レイアウト・ルーティングの骨格
  entities/         ドメイン型定義（question, progress, exam, chapter）
  schemas/          Zodスキーマ（question, content, progress）
  features/         画面単位の機能（drill, review, exam, materials-viewer, dashboard, settings）
  shared/
    lib/            純粋関数ロジック（SRS、模試配分、採点、DB層、選択肢シャッフル等）
    store/          Zustandストア（セッション中の一時状態）
    hooks/          Reactフック
    ui/             共通UIコンポーネント
    config/         設定値（模試の章別配分設定など）
tests/
  unit/             Vitestによる単体テスト
  e2e/              PlaywrightによるE2Eテスト
public/             静的ファイル（アイコン、_redirects等）
```

## 4. データスキーマ

### 4.1 設問データ（`questions/chNN/{basic,standard,advanced}.json`）

Zodスキーマ（`src/schemas/question.schema.ts`）そのまま掲載する。これが設問データの正本の形式。

```typescript
import { z } from "zod";

export const difficultySchema = z.enum(["basic", "standard", "advanced"]);
export const reviewStatusSchema = z.enum(["draft", "approved", "needs_revision"]);
export const skillTagSchema = z.enum(["暗記", "比較", "関係性", "適用判断"]);

// 設問文が肯定形か否定形か。省略時は肯定形。全問が肯定形に偏ると、設問文を読まず
// 選択肢の見た目だけで解けてしまうため導入。
export const questionFormSchema = z.enum(["affirmative", "negative"]);

// 出題スタイル。省略時は"standard"（通常の4択・完全文選択式）。
// "fill_in_blank": 設問文中に空欄（丸括弧内を空白にする、または「（ア）」等のラベル付き空欄）を
// 含み、選択肢がその空欄に入る語句・語句の組み合わせの候補となる出題スタイル。
// スキーマ・採点ロジックはstandardと完全に同一。
export const questionStyleSchema = z.enum(["standard", "fill_in_blank"]);

// 解答形式。省略時は"single"（4択から1つ）。
// "multiple": 当てはまるものを全て選ぶ形式。correctAnswersで正解を2〜3個示し、
// 選んだ組が完全一致した場合だけ正解（部分点なし）。
export const answerTypeSchema = z.enum(["single", "multiple"]);

// 問題の区分。省略時は"chapter"（教材本文に基づく通常の問題）。
// "term_check": 用語確認ドリル。教材本文にないシラバス上のキーワードを補う補遺が出典。
// "calculation": 計算問題。補遺が出典、確率統計・ネットワーク計算等を数値で答える。
// term_check/calculationは公式テキスト本文との照合が一部未実施のため模擬試験には出題しない。
// "principle": 原理理解。定義の暗記だけでは解けない「なぜそうなるか」を問う。模擬試験には出題しない。
export const questionCategorySchema = z.enum(["chapter", "term_check", "calculation", "principle"]);

export const SUPPLEMENT_ONLY_CATEGORIES: readonly string[] = ["term_check", "calculation"];
export const SUPPLEMENT_SOURCE_PREFIX = "materials/supplements/";

export const MULTIPLE_MIN_CHOICES = 4;
export const MULTIPLE_MAX_CHOICES = 6;
export const MULTIPLE_MIN_CORRECT = 2;
export const MULTIPLE_MAX_CORRECT = 3;

export const questionTagsSchema = z
  .object({
    contentTags: z.array(z.string().min(1)).min(1), // 個別概念タグ（例: AI効果、チューリングテスト）
    skillTags: z.array(skillTagSchema).min(1), // 出題意図の分類
    crossChapterTags: z.array(z.string().min(1)).default([]), // 章横断の伏線の注記
  })
  .strict();

export const questionSchema = z
  .object({
    id: z.string().min(1),
    chapterId: z.string().regex(/^ch\d{2}$/),
    sectionId: z.string().regex(/^ch\d{2}-s\d{2}$/),
    difficulty: difficultySchema,
    category: questionCategorySchema.optional(),
    questionForm: questionFormSchema.optional(),
    questionStyle: questionStyleSchema.optional(),
    answerType: answerTypeSchema.optional(),
    question: z.string().min(1),
    choices: z.array(z.string().min(1)).min(4).max(MULTIPLE_MAX_CHOICES),
    correctAnswer: z.number().int().min(0).max(3).optional(), // single用
    correctAnswers: z.array(z.number().int().min(0)).optional(), // multiple用（2〜3個）
    explanation: z.string().min(1),
    choiceExplanations: z.array(z.string().min(1)).min(4).max(MULTIPLE_MAX_CHOICES),
    tags: questionTagsSchema,
    sourceFile: z.string().min(1),
    sourceHeading: z.string().min(1),
    sourceReference: z.string().min(1), // 画面に表示する「教材参照」の文言
    contentVersion: z.string().min(1),
    asOfDate: z.string().min(1).optional(), // 法律・制度等、更新されうる内容の確認基準日
    createdAt: z.string().min(1),
    reviewStatus: reviewStatusSchema,
  })
  .strict();
// 実際のバリデーション（.superRefine）は本文中の「8. 品質ゲート」を参照。
// 要点: single問題は選択肢4つ・correctAnswer必須／multiple問題は選択肢4〜6・correctAnswers
// 2〜3個必須で設問文に「全て選べ」等を含む／choiceExplanationsはchoicesと同数／
// term_check・calculationは補遺が出典であること、それ以外は補遺を出典にしないこと、を強制する。
```

### 4.2 教材構造化データ（`content/chapters/chNN.json`、`content/manifest.json`）

`materials/chapters/*.md`をビルドスクリプト（`scripts/build-content.ts`）で変換した中間データ。
アプリ実行時はこのJSONだけを読み込み、Markdownパースは行わない。

```typescript
export const sectionSchema = z.object({
  sectionId: z.string().regex(/^ch\d{2}-s\d{2}$/),
  index: z.number().int().positive(),
  title: z.string().min(1),
  introType: z.enum(["image", "concise"]),
  introText: z.string().min(1),
  mechanismText: z.string().min(1).optional(),
  keyPoints: z.array(z.string().min(1)).min(1),
});

export const chapterSchema = z.object({
  chapterId: z.string().regex(/^ch\d{2}$/),
  number: z.number().int().positive(),
  title: z.string().min(1),
  sourceFile: z.string().min(1),
  contentHash: z.string().min(1),
  recommendedOrderIndex: z.number().int().nonnegative(),
  learningGoals: z.array(z.string().min(1)).min(1),
  sections: z.array(sectionSchema).min(1),
  transitionNote: z.string().min(1).optional(),
  summary: z.object({
    conceptMap: z.string().min(1),
    supplementaryTerms: z.array(
      z.object({
        term: z.string().min(1),
        importance: z.enum(["A", "B", "C"]),
        description: z.string().min(1),
      }),
    ),
    keyDistinctions: z.array(z.object({ item: z.string().min(1), criterion: z.string().min(1) })),
    checkpoints: z.array(z.string().min(1)),
  }),
});

export const manifestSchema = z.object({
  generatedAt: z.string().min(1),
  chapters: z.array(
    z.object({
      chapterId: z.string().regex(/^ch\d{2}$/),
      title: z.string().min(1),
      sourceFile: z.string().min(1),
      contentHash: z.string().min(1),
      sectionIds: z.array(z.string().regex(/^ch\d{2}-s\d{2}$/)).min(1),
    }),
  ),
});
```

### 4.3 IndexedDB（学習履歴・進捗の永続化）

DB名`g-kentei-db`、4つのストア。唯一の永続化層で、ZustandストアもUIもこの層を経由してのみ
読み書きする（`src/shared/lib/db.ts`相当）。

```typescript
export type ProgressStatus = "not_started" | "learning" | "due_for_review" | "mastered";
export type AnswerSource = "drill" | "review" | "mock_exam";

export interface AnswerHistoryEntry {
  answeredAt: string;
  result: "correct" | "incorrect";
  selectedIndex: number; // 未回答は-1。複数選択式では1つ目の選択
  selectedIndices?: number[]; // 複数選んだときの全選択
  source?: AnswerSource;
}

export interface QuestionProgress {
  questionId: string;
  status: ProgressStatus;
  srsStage: number; // 0-4
  attempts: number;
  incorrectCount: number;
  correctStreak: number;
  lastAnsweredAt: string | null;
  nextReviewAt: string | null;
  bookmarked: boolean;
  history: AnswerHistoryEntry[];
}
// ストア1: questionProgress（keyPath: questionId）

export interface StudySessionLog {
  sessionId: string;
  type: "drill" | "review" | "mock_exam" | "material_reading";
  startedAt: string;
  endedAt: string | null;
  chapterIds: string[];
  questionIds: string[];
  scoreSummary?: { correct: number; total: number };
  supplementQuestionIds?: string[]; // 復習で出題数不足を補充した問題のID
}
// ストア2: studySessionLog（keyPath: sessionId）

export interface MaterialReadState {
  sectionId: string;
  readAt: string | null;
}
// ストア3: materialReadState（keyPath: sectionId）

export type ThemeSetting = "light" | "dark" | "system";
export interface UserSettings {
  id: "singleton";
  theme: ThemeSetting;
  keyboardShortcutsEnabled: boolean;
}
// ストア4: userSettings（keyPath: id、常に1レコードのみ）
```

データのエクスポート・インポート（設定画面の機能）は、上記4ストアの全件を1つのJSONに
まとめて書き出し／丸ごと置き換える形で実装する。

## 5. 主要アルゴリズム（そのまま移植推奨）

### 5.1 SRS（間隔反復）: 簡易Leitner方式、5段階固定間隔

```typescript
export const SRS_STAGE_INTERVALS_DAYS = [1, 3, 7, 14, 30] as const;
export const MAX_SRS_STAGE = SRS_STAGE_INTERVALS_DAYS.length - 1;

// 正解: 段階を1つ進める。段階4到達で習得済み(mastered)。
// 誤答: 段階を0へ戻さず原則1〜2段階下げる。ただし初回誤答・連続誤答は早期再出題(段階0)。
function computeNextStageOnIncorrect(progress: QuestionProgress): number {
  const isFirstAttempt = progress.attempts === 0;
  const lastEntry = progress.history[progress.history.length - 1];
  const isConsecutiveWrong = lastEntry !== undefined && lastEntry.result === "incorrect";
  if (isFirstAttempt || isConsecutiveWrong) return 0;
  const drop = progress.srsStage >= 2 ? 2 : progress.srsStage;
  return Math.max(progress.srsStage - drop, 0);
}
// applyAnswer()は、正解なら srsStage+1(上限4)・nextReviewAtを対応する間隔日数後に設定、
// 誤答ならcomputeNextStageOnIncorrect()の結果をsrsStageにし、同様にnextReviewAtを設定する。
// isDueForReview()は nextReviewAt <= 現在時刻 で判定する。
```

### 5.2 模擬試験の出題配分（教材の分量ベース、最大剰余法）

設定値（章ごとの重み・比率の上下限。教材の節数を重みの代理指標にしている）:

```typescript
export const EXAM_COMPOSITION_CONFIG = {
  version: "1.0.0",
  basis: "content_volume",
  perChapter: [
    { chapterId: "ch01", weight: 5, minRatio: 0.05, maxRatio: 0.099 },
    { chapterId: "ch02", weight: 6, minRatio: 0.051, maxRatio: 0.118 },
    { chapterId: "ch03", weight: 8, minRatio: 0.068, maxRatio: 0.158 },
    { chapterId: "ch04", weight: 7, minRatio: 0.059, maxRatio: 0.138 },
    { chapterId: "ch05", weight: 12, minRatio: 0.101, maxRatio: 0.2 },
    { chapterId: "ch06", weight: 7, minRatio: 0.059, maxRatio: 0.138 },
    { chapterId: "ch07", weight: 6, minRatio: 0.051, maxRatio: 0.118 },
    { chapterId: "ch08", weight: 5, minRatio: 0.05, maxRatio: 0.099 },
    { chapterId: "ch09", weight: 7, minRatio: 0.059, maxRatio: 0.138 },
    { chapterId: "ch10", weight: 8, minRatio: 0.068, maxRatio: 0.158 },
  ],
};
// 計算問題（category: "calculation"）は出題数の上限2%（四捨五入）。
// 根拠: 公式テキスト章末問題123問中2問(約2%)、本試験の受験者の印象で145問中3問程度。
export const CALCULATION_MAX_RATIO = 0.02;
```

配分アルゴリズム（`allocateExamQuestionCounts`）:

1. 重みから素の比率を求める。
2. `minRatio`/`maxRatio`でクリップし、合計が1になるよう再正規化する。
3. 最大剰余法で整数の出題数に配分する。
4. 章の保有問題数を超える場合は上限でキャップし、超過分を他章へ重み比例で再配分する。

出題選択（`selectExamQuestionIds`）:

- 過去の模試で出題済みの問題は、未出題の問題を使い切った後にだけ使う。
- 計算問題が上限を超えたら、同じ章の他の問題（未使用優先）に差し替える。
- 最終的な出題順はシャッフルする。

採点（`scoreExam`、answerType: multipleにも対応）:

```typescript
// isCorrectSelection: 選んだ組（重複除去・昇順ソート済み）が正解の組と完全一致するときだけ正解
// （部分点なし）。単一選択問題は選択肢1つの配列として同じロジックで扱う。
export function isCorrectSelection(question: Question, selected: readonly number[]): boolean {
  const correct = getCorrectIndices(question); // single: [correctAnswer]、multiple: 昇順ソート済みcorrectAnswers
  const chosen = [...new Set(selected)].sort((a, b) => a - b);
  return chosen.length === correct.length && chosen.every((v, i) => v === correct[i]);
}
```

章別・難易度別の集計（正答数／出題数／未回答数）も同時に算出する。

### 5.3 章別ドリルの優先度選択（弱点優先の反復練習）

```typescript
// 優先度（小さいほど先に出す）
// 0: 直近の回答が誤答
// 1: 過去に誤答があり、まだ連続正解が2回未満
// 2: 未回答
// 3: それ以外（安定して正解している問題）
function drillPriority(progress: QuestionProgress | undefined): number {
  if (!progress || progress.attempts === 0) return 2;
  if (progress.correctStreak === 0) return 0;
  if (progress.incorrectCount > 0 && progress.correctStreak < 2) return 1;
  return 3;
}
// 優先度3の中では「連続正解が少ない→最後の回答が古い」順にする。
// 出題数オプション: 10/15/20問（既定10）。ランダム出題ON/OFFの切替可。
```

### 5.4 選択肢の表示順シャッフル

正答インデックス自体（`correctAnswer`/`correctAnswers`）は変更せず、表示順だけをセッション
開始時に1回だけランダム化し、以後は固定する（章別ドリル・模試とも共通。クリック時は元
インデックスに戻して採点・保存する）。位置（1〜4番目）の見た目だけで推測正答できることを防ぐ。

## 6. 画面・機能仕様

### 6.1 教材閲覧

- 章一覧→章ごとの節一覧→節の本文表示、という階層。
- 節を開いたら既読として記録（`MaterialReadState`）。ダッシュボードの進捗表示に使う。

### 6.2 章別ドリル

- 章・出題数（10/15/20）・ランダム出題有無を選んで開始。
- 1問ずつ表示。選択肢クリック直後に**即座に**正誤・正解・各選択肢の解説・教材参照リンクを
  表示する（模試とは異なり、ドリルは学習目的のため即時フィードバックが前提）。
- ブックマーク切替ボタンを常設。
- 全問終了後、結果一覧（問題ごとの正誤）を表示。**正解・不正解を問わず**、各問題に
  「あなたの回答／正解／解説／教材参照」を表示する（正解の問題も解説を読めることで理解が
  深まるとの利用者フィードバックに基づく仕様）。

### 6.3 復習

- 3種類の対象をタブ切替で選べる: SRS期限到来、誤答のみ、ブックマークのみ（全10章横断）。
- 画面構成・即時フィードバックはドリルと同じ。対象数が出題数に満たない場合は補充した問題を
  記録する（`supplementQuestionIds`）。

### 6.4 模擬試験

- 出題数・制限時間を設定して開始。
- 全問を一覧できる「問題ジャンプ」グリッドと、「後で確認する」フラグを問題ごとに付けられる。
- **受験中は正誤フィードバックを一切表示しない**（本試験の条件に近づけるため。章別ドリル・復習とは
  明確に異なる設計判断）。
- 制限時間が来たら自動提出。手動提出も可能。
- 結果画面: 総合成績（正答数・正答率・未回答数）、章別成績、難易度別成績、問題ごとの結果一覧。
  問題ごとの結果は、ドリル結果画面と同様に**正解・不正解いずれも**「あなたの回答（不正解時のみ）
  ／正解／解説／教材参照」を表示する。
- 模試の出題比率は「教材の分量に基づく配分であり、本試験の公式配点ではない」旨を画面に明記する
  （公式の配点比率を装わないため）。

### 6.5 ダッシュボード・弱点分析

- 全10章横断の正答率・章別正答率・難易度別正答率・未読教材の集計。
- 直近の学習セッション履歴。

### 6.6 設定

- テーマ（ライト/ダーク/システム）、キーボードショートカットON/OFF。
- データのエクスポート（IndexedDB全ストアをJSONで書き出し）・インポート（検証後に丸ごと置換）・
  初期化（全ストアをクリア）。

## 7. 教材・設問の作成ルール（CLAUDE.md相当、最優先で遵守する）

1. 教材の用語・定義・説明順・章構成を尊重する。
2. 教材に記載のない内容を、教材由来であるかのように追加しない（周辺知識を使う場合は出典を
   補遺扱いにし、`category: "term_check"`等で明示的に区別する）。
3. 教材本文は原則として編集しない。
4. 問題・選択肢・解説には、参照章と参照節をメタデータとして付与する（`chapterId`/`sectionId`）。
5. 正解が複数解釈できる問題を作らない。
6. 誤答選択肢は、本文と矛盾する理由を説明できるものにする（`choiceExplanations`で明示）。
7. 法律・制度・試験情報など更新されうる内容は、教材の確認基準日を明示する（`asOfDate`）。
8. 内容が競合する場合（章別Markdownと全文版）は、勝手に補正せず差異を報告する。
9. 一度に全面実装せず、まず教材構造を分析し、設計案とデータスキーマを提示してから、
   1章分で試作→品質確認→全章展開、という順で進める。

### 設問の多様性・推測不可能性のルール（後から追加された重要な品質基準）

- 設問文は肯定形・否定形を混在させる（全問肯定形だと選択肢の見た目だけで解けてしまう）。
  目安: 否定形比率 約28%前後。
- 出題スタイルは`standard`に加え`fill_in_blank`（穴埋め）も使う。JDLA公式サイトの例題・
  購入教材の双方で実在が確認されている形式。
- 正答の選択肢だけが他より著しく長い・詳しいと、内容を理解していなくても「長い方を選ぶ」
  で正解できてしまう。正答／誤答の文字数バランスに注意し、誤答にも具体的な説明を持たせる。
- 誤答選択肢に「無関係である」「完全に解決した」等の極端な断定表現を使わない（本文の近接概念を
  使った具体的な誤りにする）。
- 同一概念を複数章・複数難易度で扱う場合（意図的な反復学習）は問題ないが、無自覚な重複は避ける。

## 8. 品質ゲート

ビルド・デプロイの前に必ず通す検証一式（CI・ローカルとも同じコマンド）。

```bash
npm run lint              # ESLint
npm run format:check      # Prettier整形チェック
npm run typecheck         # tsc -b --noEmit
npm run test               # Vitest単体テスト
npm run validate:questions # 設問データのスキーマ検証＋品質ヒューリスティック警告
npm run build              # tsc -b && vite build
# 上記5つ + buildをまとめたものが `npm run ci`
npm run test:e2e           # Playwright E2E（本番相当ビルドに対して実行）
```

`validate:questions`が検証する主なルール（`question.schema.ts`の`.superRefine`相当）:

- `choiceExplanations`は`choices`と同じ数。
- `answerType`省略時/"single"：選択肢は4つ、`correctAnswer`必須、`correctAnswers`は使わない。
- `answerType: "multiple"`：選択肢は4〜6、`correctAnswers`は2〜3個・重複なし・範囲内、
  設問文に「全て選べ」または「いくつでも選べ」を含む、`questionForm`は否定形にしない
  （公式テキストに否定形の「全て選べ」問題は存在しないため）。
- `category`が`term_check`/`calculation`なら`sourceFile`は`materials/supplements/`配下、
  それ以外（`chapter`/`principle`）なら補遺を出典にしない。

このほか、スキーマでは強制しないがスクリプトが警告として検出するヒューリスティック
（論点重複の疑い、誤答の近接概念不足、正答文の長さ偏り、極端な断定表現など）がある。
警告は「エラーではなく人がレビューする参考情報」として扱い、全件の機械的修正は求めない。

## 9. ホスティング・配布・認証

- **静的ホスティング**: Cloudflare Pages（`dist/`をデプロイ）。GitHub Actionsから
  `wrangler pages project list`で存在確認→無ければ`wrangler pages project create`→
  `wrangler pages deploy`、という順で自動化する（Cloudflareダッシュボードでの手動
  Direct Uploadは使わない）。
- **認証**: Cloudflare Access（Zero Trust）。対象ドメインの**パスは必ず空欄（ドメイン全体）**に
  する。特定パスだけに絞ると、JSバンドルや設問データ等の静的アセットが認証なしで取得できて
  しまう。認証方式はメールアドレス宛のワンタイムPIN（追加のIDプロバイダ不要）。許可する
  メールアドレスをポリシーのIncludeに追加するだけで利用者を増減できる（無料枠50ユーザーまで）。
- **SPAのルーティング対応**: `public/_redirects`に`/* /index.html 200`を置く（Cloudflare Pagesの
  既定ではSPAの直接URLアクセス・再読み込みが404になるため）。
- **CI/CDゲート**: GitHub Actionsで、品質ゲート（lint/format/typecheck/test/validate/build）と
  E2Eテストがすべて成功した場合のみデプロイを実行する。
- **PWA/オフライン**: `vite-plugin-pwa`。`registerType: "prompt"`を推奨（後述の教訓を参照）。

## 10. 実装時に踏んだ落とし穴（教訓、同じ遠回りを避けるために必読）

1. **PWAの更新が反映されない**: `vite-plugin-pwa`の既定の自動注入スクリプト（`injectRegister:
"auto"`）は素の`navigator.serviceWorker.register()`のみで、新しいService Workerが有効化
   されても開いたままのタブを再読み込みしない。`virtual:pwa-register`経由で`registerSW()`を
   自前のコードから呼ぶこと。ただし`injectRegister`を明示的に`false`にすると、Workbox側の
   `skipWaiting`/`clientsClaim`の自動設定が無効化され、新しいService Workerが`waiting`のまま
   固まる副作用がある。`injectRegister`は既定値（`"auto"`）のまま、コード内で
   `virtual:pwa-register`をimportするだけにすること（ライブラリが自動検出して適切に処理する）。
2. **模試・ドリルの途中でページが勝手に再読み込みされる**: 上記の対策を`registerType:
"autoUpdate"`で行うと、新しい版を検知した瞬間に強制リロードされ、模試の回答中にデータが
   消えることがある。`registerType: "prompt"`にして、新しい版を検知したら画面上部に
   お知らせを出し、利用者が「再読み込みする」を押したときだけ切り替える設計にすること。
3. **Cloudflare Pagesのエッジキャッシュで`sw.js`が更新に気づかない**: `/sw.js`・
   `/manifest.webmanifest`・`index.html`等の未ハッシュ化ファイルに明示的な`Cache-Control:
no-cache, no-store, must-revalidate`を`public/_headers`で指定しないと、デプロイ後も
   古いService Workerがエッジにキャッシュされたまま配信され続けることがある。
4. **ログイン期限切れ後に画面遷移だけキャッシュから返ってしまう**: HTML（画面遷移）は
   事前キャッシュせずネットワーク優先（`NetworkFirst`）にする。事前キャッシュしていると、
   Cloudflare Accessのログイン期限が切れた後もキャッシュのHTMLを返し続け、ログイン画面に
   遷移しないまま古いビルドから抜け出せなくなる。
5. **設問データが増えるとService Workerの事前キャッシュ上限を超える**: 問題データをJSへ
   バンドルしているため、問題数が増えるほど本体JSが肥大化する。Workboxの既定上限（2MiB）を
   超えるとビルドエラーになる。上限を引き上げる（例: 4MiB）か、問題データの分割読み込みを
   検討する。
6. **Windowsデスクトップアプリ化（Tauri）はLinux環境からのクロスコンパイルでは実機で動かない**:
   `WebView2Loader.dll`がビルド環境に存在せず同梱されない。Windows実機かGitHub Actionsの
   Windowsランナーでビルドする必要がある（この独立再構築では、Webアプリとして完結させる
   方針を推奨し、デスクトップアプリ化は対象外としている）。

## 11. 引き渡すデータ資産の範囲

この設計図と合わせて、以下をファイル一式として引き渡す（GitHubリポジトリそのものではなく、
ファイルのコピーとして）。

- `materials/`（教材Markdown一式、章別・補遺・全文版・INDEX.md）
- `content/`（教材の構造化JSON、`scripts/build-content.ts`相当で再生成も可能）
- `questions/`（現在632問、10章 × basic/standard/advanced、一部chapterに`fill_in_blank`・
  `multiple`・`term_check`/`calculation`/`principle`を含む）

これにより、設問データの再作成（最も工数のかかる作業）を重複して行う必要がない。

## 12. 「同等」と言える受け入れ基準

- `questions/`配下のデータをそのまま読み込んで、章別ドリル・復習・模擬試験・ダッシュボードが
  動作する。
- 正解・不正解に関わらず解説が表示される（6.2/6.4節の仕様）。
- オフラインで（初回アクセス後）ドリル・復習・模擬試験の主要画面に遷移でき、回答が保存される。
- 認証されていない第三者が、HTML・JS・設問データ・manifest・Service Workerのいずれにも
  到達できない。
- `npm run ci`相当の品質ゲートと、章別ドリル・模試・設定のゴールデンパスを確認するE2Eテストが
  通る。
