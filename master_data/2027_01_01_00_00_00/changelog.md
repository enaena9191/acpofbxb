# master_data changelog: 2026_12_30_00_00_00 → 2027_01_01_00_00_00

## 总览

| 表 | 新增 | 删除 | 调整 |
|---|---:|---:|---:|
| weapons | 0 | 0 | 2 |

## weapons

### 调整 (2)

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

---

★ 跳过的 derived 表(非 local-master.dat 产物,需 server response 聚合):
- `memory_slot_skills.json`
- `npc_motions.json`
