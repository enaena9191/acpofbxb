# master_data changelog: 2026_12_28_20_05_53 → 2026_12_29_16_18_42

## 总览

| 表 | 新增 | 删除 | 调整 |
|---|---:|---:|---:|
| weapons | 2 | 0 | 0 |
| materials | 4 | 0 | 0 |
| items | 8 | 0 | 0 |
| pictures | 1 | 0 | 0 |
| evolution_recipes | 1 | 0 | 0 |
| attack_motions | 1 | 0 | 0 |

## weapons

### 新增 (2)

- [`170301`](weapons.json#L287414) 未王カガミ
  - base_name: 未王カガミ (costume: 魔装)
  - element=火(1) / type=杖棒(4) / rarity=SS(4) / cv=遠野ひかる
  - max stats: HP=9870 / ATK=19470 / DEF=12400 / SPD=28 / BREAK=5440
  - hit_counts=[1, 3, 9] (3段)  motion_speed=[1.6/1.8/1.2]  mp=720
  - three_size=89/57/86 / initial_slot=3
  - BD: 望みて崇めよ偶像大未 (arts_id=703)
    - description: 敵全体に超強力な77連ダメージ＆敵を強制ブレイク
    - cost=4 / hit_count=77 / value=1.3 / additional_value=0.0
  - innate skills (5):
    - DamageLimitBreak Addition +1000000000.0 — 味方全体のダメージ上限が10億アップ【熟度UPにつれてさらに効果値がUP(最大約21億)】
    - Attack Multiply ×2.0 — 味方全体の魔剣の攻撃力が2倍
    - Enemy_BreakAttack Multiply ×5.0 — ブレイク時に火属性の魔剣の攻撃力が5倍
    - SapphireDrop Multiply ×2.0 — 火属性の魔剣の獲得するサファイアの量がかなり増加
    - EventDropRate Multiply ×2.0 — 変装してマスターとお忍びデートした経験により完璧で究極のパパラッチ突破術が身につき、【大炎上!?カウントダウンライブ！】で「作戦貢献度」の取得数が上がる
- [`170302`](weapons.json#L287628) 未王カガミ【極】
  - base_name: 未王カガミ (costume: 極魔装)
  - element=火(1) / type=杖棒(4) / rarity=SS(4) / cv=遠野ひかる
  - max stats: HP=12830 / ATK=25300 / DEF=16120 / SPD=28 / BREAK=7070
  - hit_counts=[2, 3, 12] (3段)  motion_speed=[1.6/1.8/1.2]  mp=720
  - three_size=89/57/86 / initial_slot=4
  - BD: 望みて崇めよ偶像大未 (arts_id=703)
    - description: 敵全体に超強力な77連ダメージ＆敵を強制ブレイク
    - cost=4 / hit_count=77 / value=1.3 / additional_value=0.0
  - innate skills (5):
    - DamageLimitBreak Addition +1000000000.0 — 味方全体のダメージ上限が10億アップ【熟度UPにつれてさらに効果値がUP(最大約21億)】
    - Attack Multiply ×2.0 — 味方全体の魔剣の攻撃力が2倍
    - Enemy_BreakAttack Multiply ×5.0 — ブレイク時に火属性の魔剣の攻撃力が5倍
    - SapphireDrop Multiply ×3.0 — 火属性の魔剣の獲得するサファイアの量が大幅に増加
    - EventDropRate Multiply ×2.0 — 変装してマスターとお忍びデートした経験により完璧で究極のパパラッチ突破術が身につき、【大炎上!?カウントダウンライブ！】で「作戦貢献度」の取得数が上がる

## materials

### 新增 (4)

- [`53010231`](materials.json#L21577) 初夢のお告げ【寿】 rarity=5
  - 雲の上まで背が伸びるかも…♪
[スピードがUP][上限値:超絶高]
- [`53020309`](materials.json#L22207) 初夢のお告げ【賀】 rarity=5
  - 食っちゃ寝しても良いんだね♪
[ﾓｰｼｮﾝ速度がUP][上限値:超高]
- [`54150108`](materials.json#L24391) 最高潮ヒートアップ rarity=5
  - みんな！盛り上がっていくよー♪
[火のみ][ﾀﾞﾒｰｼﾞ上限がUP][上限値:超高]
- [`56020021`](materials.json#L24881) メェーいっぱいいこう rarity=5
  - だけど気ばらず柔らかく…ってね★
[攻撃時にルビー量がUP][上限値:超高]

## items

### 新增 (8)

- [`6285`](items.json#L7187) 1月魔装交換クーポン
  - 2月15日16時までショップで特定魔剣の魔装と交換できるクーポン。
- [`9165`](items.json#L26887) 開運コイン
  - 開運ショップで豪華景品と交換できる
新年のご利益を込めたコイン。
- [`13305`](items.json#L33427) 初夢のお告げ【寿】
  - 変換用だよ！
- [`13306`](items.json#L33445) 初夢のお告げ【賀】
  - 変換用だよ！
- [`15374`](items.json#L33859) 【裏式】スタージュエル
  - 膨大な魔力から偶然精製された
稀少鉱石。ダイヤに似た別物。
- [`40867`](items.json#L129367) 【期間限定】裏式･超強化の鍵
  - 1月18日16時までショップで特定魔剣の熟度をあげられる鍵。
- [`2500052`](items.json#L166999) おみくじ2027【大吉】
  - あけおめブキダス2027挑戦者の証
- [`3010164`](items.json#L167449) あけおめ製造チケット2027
  - 2027年のあけおめブキダス登場魔剣を
製造できる術符。ランクSS率5%!!

## pictures

### 新增 (1)

- [`9088`](pictures.json#L21414) 未だ見ぬ未来へ2027♪
  - skill: ソウルEXPが2%UP

## evolution_recipes

### 新增 (1)

- `170301`

## attack_motions

### 新增 (1)

- [`844`](attack_motions.json#L3367) 鑑未

---

★ 跳过的 derived 表(非 local-master.dat 产物,需 server response 聚合):
- `memory_slot_skills.json`
- `npc_motions.json`
