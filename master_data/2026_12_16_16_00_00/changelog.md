# master_data changelog: 2026_12_15_16_00_00 → 2026_12_16_16_00_00

## 总览

| 表 | 新增 | 删除 | 调整 |
|---|---:|---:|---:|
| weapons | 2 | 0 | 0 |
| items | 5 | 0 | 0 |
| evolution_recipes | 2 | 0 | 0 |
| attack_motions | 2 | 0 | 0 |

## weapons

### 新增 (2)

- [`147203`](weapons.json#L192537) 祈剣マカブイン×ミサ【極弐】
  - base_name: 祈剣マカブイン×ミサ (costume: 極弐魔装)
  - element=光(4) / type=騎槍(8) / rarity=S(3) / cv=山本希望
  - max stats: HP=15050 / ATK=11500 / DEF=10140 / SPD=31 / BREAK=2030
  - hit_counts=[5, 4, 9] (3段)  motion_speed=[2.0/2.0/1.2]  mp=301
  - three_size=気になるなら測ってもいいよ♪ / initial_slot=4
  - BD: TOKIMEKI♥セイントラヴウェイブ (arts_id=10472)
    - description: 敵全体に超強力な33連ダメージ＆敵を強制ブレイク
    - cost=6 / hit_count=33 / value=4.12 / additional_value=0.0
  - innate skills (2):
    - Attack Multiply ×1.74232 — 光属性の魔剣の攻撃力が絶大にアップ【熟度UPにつれてさらに効果値UP】
    - Enemy_BreakAttack Multiply ×3.0 — ブレイク時に光属性の魔剣の攻撃力が3倍
- [`158503`](weapons.json#L242414) ぺるりあ【極弐】
  - base_name: ぺるりあ (costume: 極弐魔装)
  - element=闇(5) / type=杖棒(4) / rarity=A(1) / cv=夏吉ゆうこ
  - max stats: HP=4910 / ATK=2810 / DEF=5070 / SPD=31 / BREAK=2400
  - hit_counts=[5, 6, 7] (3段)  motion_speed=[2.5/2.0/1.0]  mp=90
  - three_size=70/59/70 / initial_slot=3
  - BD: ぺるりあ！るるるきゅるきゅ！ (arts_id=10585)
    - description: 敵全体に14連ダメージ＆20秒間ﾓｰｼｮﾝ30%UP
    - cost=5 / hit_count=14 / value=3.93 / additional_value=0.0
  - innate skills (1):
    - Attack Multiply ×1.1 — 闇属性の魔剣の攻撃力がアップ

## items

### 新增 (5)

- [`147201`](items.json#L150775) 夢幻深層祈剣マカブイン×ミサ
  - 古代石版に深く刻み込まれた
祈剣マカブイン×ミサの深層記憶。
- [`147202`](items.json#L150793) 祈剣マカブイン×ミサジーン
  - 進化の為の情報が詰め込まれた
祈剣マカブイン×ミサの覚醒術式。
- [`147203`](items.json#L150811) 祈剣マカブイン×ミサハート
  - 強き想いから生まれた
祈剣マカブイン×ミサの残留思念。
- [`147204`](items.json#L150829) 祈剣マカブイン×ミサコア
  - 魔力結晶に封印された
祈剣マカブイン×ミサのコア。
- [`147205`](items.json#L150847) 特殊設計書祈剣マカブイン×ミサ
  - 極弐改造について記された
祈剣マカブイン×ミサの特殊設計書。

## evolution_recipes

### 新增 (2)

- `147202`
- `158502`

## attack_motions

### 新增 (2)

- [`842`](attack_motions.json#L3359) 銀河2
- [`843`](attack_motions.json#L3363) 聖歌2

---

★ 跳过的 derived 表(非 local-master.dat 产物,需 server response 聚合):
- `memory_slot_skills.json`
- `npc_motions.json`
