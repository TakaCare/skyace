# SkyAce for License LP – Figma設計書

## 1. コンセプト
- 方向性: **信頼感 / 先進性 / 清潔感 / BtoBの誠実さ**
- 既存の添付HTMLは未来感が強く、やや装飾寄り。今回は**国家資格対策・教育品質向上・導入判断のしやすさ**を軸に再設計。
- ロゴの青系を基調に、情報の読みやすさを最優先。

## 2. Figmaフレーム
- Desktop: 1440px 幅
- Mobile: 390px 幅
- Max content: 1180px
- 8px grid使用

## 3. カラートークン
- Primary: `#0284C7`
- Primary Light: `#0EA5E9`
- Deep Navy: `#0B3A68`
- Text: `#0F172A`
- Muted: `#475569`
- Surface: `#FFFFFF`
- Surface Blue: `#EEF7FF`
- Border: `#D7E7F6`

## 4. タイポ
- H1: 60 / 1.05 / 900
- H2: 44 / 1.15 / 900
- H3: 28 / 1.2 / 800
- Body L: 19 / 1.7 / 400
- Body: 16 / 1.7 / 400
- Small: 13 / 1.6 / 500
- Button: 15 / 1 / 800

## 5. セクション構成
1. Top bar（Japan Drone 2026出展情報）
2. Header（ロゴ / グロナビ / CTA）
3. Hero
   - eyebrow
   - H1
   - リード文
   - 3つの要点カード
   - CTA 2つ
   - 右カラム: 製品概要パネル + KPI
4. Problem（課題提示 4カード）
5. Solution banner（1行で価値をまとめる帯）
6. Features（課題→機能→結果の3段構成を3セクション）
7. Stats（数値実績4枚）
8. Pricing（3プラン比較カード）
9. Testimonials（導入事例 3件）
10. FAQ（3件）
11. Final CTA
12. Footer

## 6. 主要コンポーネント
### Button
- Primary: Blue gradient / white text / radius 14
- Secondary: white / border / deep navy text

### Card
- Radius 18-24
- Border 1px `#D7E7F6`
- Shadow `0 18px 44px rgba(2,132,199,.12)`

### Section spacing
- Desktop: 78-96px
- Mobile: 56-72px

## 7. ヒーローの狙い
- 元データは未来感・イベント訴求が先行していた。
- 今回は**「国家資格試験の合格率を、構造的に引き上げる」**を核に、
  - 試験基準準拠
  - 自動採点
  - 実機再現
  を即理解させる。
- 右パネルは問い合わせ前の不安を減らすための**導入判断材料**として機能。

## 8. 機能セクションのUIルール
- 2カラム（ビジュアル / 説明）
- 説明側は必ず
  1. 課題
  2. 機能
  3. 結果
  の順で見せる
- 画像がなくても、ダッシュボード風UIモックで成立するよう設計

## 9. 提出時の見せ方
- コンペ中は
  - Hero
  - Feature 1
  - Pricing
  の3フレームを優先提出すると強い
- 「情報がわかりやすい」「導入判断がしやすい」が評価軸

## 10. 備考
- 元の添付index.htmlは、ヒーロー / 動画 / 機能 / 比較 / 料金 / 導入事例 / CTA / 問い合わせという大枠構成を備えていたため、その骨格は活かしつつ再設計した。
- ロゴは `logo.png` をそのまま使用想定。
