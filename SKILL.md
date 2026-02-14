---
name: bf-quest-api
description: Common API functions for BF Quest game development (Utils, GameManager, NotificationManager, Item systems). Use when working with game mechanics, UI systems, notifications, items, or common utilities in the BF Quest project.
---

# BF Quest API Reference

> 게임 개발 시 자주 사용하는 함수들의 레퍼런스  
> 작성일: 2026-02-14

---

## 📋 목차

1. [Utils.gd - 공통 유틸리티](#utilsgd)
2. [GameManager.gd - 게임 매니저](#gamemanagergd)
3. [NotificationManager - 알림 시스템](#notificationmanager)
4. [G_ItemDB - 아이템 데이터베이스](#g_itemdb)
5. [G_ItemManager - 아이템 관리](#g_itemmanager)

---

## Utils.gd

### 플로팅 텍스트

```gdscript
Utils.show_floating_text(
    parent: Node,           # 부모 노드
    text: String,           # 표시할 텍스트
    position: Vector2,      # 위치 (화면 좌표)
    color: Color,           # 색상
    font_size: int          # 폰트 크기
) -> void
```

**예시**:
```gdscript
# 성공 메시지
Utils.show_floating_text(self, "성공!", Vector2(640, 360), Color.GREEN, 60)

# 콤보 표시
Utils.show_floating_text(self, "+ Combo 5", Vector2(820, 320), Color.GOLD, 50)
```

---

### 노드 쉐이크

```gdscript
Utils.shake_node(
    node: Node2D,           # 흔들 노드
    original_pos: Vector2,  # 원래 위치
    duration: float,        # 지속 시간 (초)
    strength: float         # 강도 (픽셀)
) -> void
```

**예시**:
```gdscript
# CG 스프라이트 흔들기
Utils.shake_node(cg_sprite, cg_base_pos, 0.3, 20.0)

# 배경 흔들기
Utils.shake_node(background, Vector2.ZERO, 0.3, 30.0)
```

---

### 피스톤 애니메이션

```gdscript
Utils.play_piston_animation(
    sprite: Node2D,         # 애니메이션할 스프라이트
    is_horizontal: bool,    # true=좌우, false=상하
    duration: float,        # 지속 시간
    sound: AudioStream      # 재생할 사운드 (옵션)
) -> void
```

**예시**:
```gdscript
# 정상위/백 (좌우)
var is_horiz = (type == TrainingType.TECHNIQUE or type == TrainingType.ENDURANCE)
Utils.play_piston_animation(cg_sprite, is_horiz, 0.6, RES_SE_WET)
```

---

### 절정 쉐이크

```gdscript
Utils.play_climax_shake(
    sprite: Node2D,         # CG 스프라이트
    background: Node,       # 배경 노드
    is_horizontal: bool,    # true=좌우, false=상하
    count: int,             # 쉐이크 횟수
    sound: AudioStream      # 재생할 사운드
) -> void  # async!
```

**예시**:
```gdscript
# 절정 연출
await Utils.play_climax_shake(cg_sprite, background, true, 12, RES_SE_WET)
```

---

### 버튼 스타일 적용

```gdscript
Utils.apply_common_button_style(
    button: Button,         # 버튼
    font_size: int          # 폰트 크기
) -> void
```

**예시**:
```gdscript
# 메뉴 버튼에 공통 스타일 적용
Utils.apply_common_button_style(btn_option1, 18)
```

---

### 아이템 정보 포매팅

```gdscript
# 아이템 효과 텍스트 생성
Utils.format_item_effects(
    item: ItemData,         # 아이템 데이터
    is_short: bool = false  # 짧은 형식 여부
) -> String

# 숫자 포매팅 (천 단위 쉼표)
Utils.format_number(value: int) -> String

# 아이템 이모지 가져오기
Utils.get_item_emoji(item: ItemData) -> String

# 레어도 색상 가져오기
Utils.get_rarity_color(rarity: String) -> Color
```

**예시**:
```gdscript
# 아이템 설명 표시
var desc = Utils.format_item_effects(item, true)
desc = desc.replace(" | ", "\n")  # 줄바꿈 처리

# 골드 표시
gold_label.text = Utils.format_number(player.gold) + " G"
```

---

## GameManager.gd

### 씬 전환

```gdscript
GameManager.change_scene_with_transition(
    path: String,           # 씬 경로
    transition_type: String = "fade"  # "fade" 또는 "slide"
) -> void
```

**예시**:
```gdscript
# 마을로 돌아가기
GameManager.change_scene_with_transition("res://Scenes/Town/TownScene.tscn")
```

---

### 사운드 재생

```gdscript
# 효과음 재생
GameManager.play_se(sound: AudioStream) -> void

# BGM 재생
GameManager.play_bgm(sound: AudioStream) -> void

# BGM 정지
GameManager.stop_bgm() -> void
```

**예시**:
```gdscript
# 효과음
GameManager.play_se(RES_SE_WET)

# BGM 변경
GameManager.play_bgm(RES_BGM_TOWN)
```

---

### 화면 효과

```gdscript
# 화이트 아웃
GameManager.play_white_out(duration: float = 0.2) -> void

# 화이트 인
GameManager.play_white_in(duration: float = 0.2) -> void
```

**예시**:
```gdscript
# 절정 시 화이트 플래시
GameManager.play_white_out(0.2)
await get_tree().create_timer(0.2).timeout
GameManager.play_white_in(0.2)
```

---

### 데이터 접근

```gdscript
# 플레이어 데이터
GameManager.player -> PlayerData

# 현재 층/구역
GameManager.get("current_floor") -> int
GameManager.get("current_zone") -> int

# 세션 데이터 (음식 등)
GameManager.get("session_food_id") -> String
GameManager.set("session_food_id", value: String)
```

**예시**:
```gdscript
# 골드 차감
GameManager.player.gold -= price

# 스탯 증가
GameManager.player.technique += 2

# 음식 버프 확인
var food_id = GameManager.get("session_food_id")
```

---

### 가격 인플레이션

```gdscript
GameManager.get_food_price(base_price: int) -> int
```

**예시**:
```gdscript
# 층에 따른 가격 인플레이션 적용
var final_price = GameManager.get_food_price(500)
```

---

## NotificationManager

**경로**: `Scripts/Managers/NotificationManager.gd`  
**싱글톤**: GameManager를 통해 접근 가능

### 🚨 중요: 토스트 알림 사용법

**❌ 잘못된 사용**:
```gdscript
GameManager.show_toast("메시지")  # 존재하지 않음!
```

**✅ 올바른 사용**:
```gdscript
NotificationManager.toast("메시지")  # NotificationManager 직접 호출
```

---

### 🍞 토스트 메시지 (간단 알림)

```gdscript
NotificationManager.toast(message: String) -> void
```

**용도**: 간단한 시스템 메시지, 일시적 알림  
**표시 시간**: 자동 (약 3초)  
**큐 시스템**: 여러 알림이 겹치지 않도록 순차 처리

**예시**:
```gdscript
# 골드 획득
NotificationManager.toast("💰 100 골드 획득!")

# 아이템 획득
NotificationManager.toast("🎁 물약을 획득했습니다!")

# 레벨업
NotificationManager.toast("⬆️ 레벨업! 기교 +2")
```

---

### 📜 퀘스트 알림

```gdscript
NotificationManager.quest_update(
    title: String,          # 퀘스트 제목
    status: String          # 진행 상황
) -> void
```

**용도**: 퀘스트 진행 상황 알림  
**표시 위치**: 기본값 RIGHT (우측), 설정 가능

**예시**:
```gdscript
# 퀘스트 수락
NotificationManager.quest_update("슬라임 토벌", "수락함")

# 진행 상황
NotificationManager.quest_update("슬라임 토벌", "진행 5/10")

# 완료
NotificationManager.quest_update("슬라임 토벌", "완료!")
```

---

### 🏆 업적 달성 알림

```gdscript
NotificationManager.achievement_unlocked(
    title: String,          # 업적 제목
    description: String = "",  # 업적 설명 (선택)
    icon_path: String = ""  # 아이콘 경로 (선택)
) -> void
```

**용도**: 업적 달성 알림  
**우선순위**: 높음 (큐 맨 앞에 삽입)

**예시**:
```gdscript
# 기본 업적
NotificationManager.achievement_unlocked("첫 전투", "첫 승리를 거두었습니다!")

# 아이콘 포함
NotificationManager.achievement_unlocked(
    "마스터 트레이너",
    "모든 스탯을 50 이상 달성",
    "res://Assets/Icons/achievement_master.png"
)
```

---

### 🔄 퀘스트 알림 정렬 설정

```gdscript
NotificationManager.set_quest_alignment(alignment: String) -> void
```

**파라미터**: `"LEFT"` 또는 `"RIGHT"`

**예시**:
```gdscript
# 좌측 정렬
NotificationManager.set_quest_alignment("LEFT")

# 우측 정렬 (기본값)
NotificationManager.set_quest_alignment("RIGHT")
```

---

### 💡 NotificationManager 사용 팁

**1. 큐 시스템 이해하기**
```gdscript
# 여러 알림을 연속으로 보내도 OK
NotificationManager.toast("첫 번째 알림")
NotificationManager.toast("두 번째 알림")
NotificationManager.toast("세 번째 알림")
# → 순차적으로 표시됨 (겹치지 않음)
```

**2. 업적은 우선순위가 높음**
```gdscript
NotificationManager.toast("일반 알림 1")
NotificationManager.toast("일반 알림 2")
NotificationManager.achievement_unlocked("업적!", "달성!") # 이게 먼저 표시됨!
NotificationManager.toast("일반 알림 3")
```

**3. 퀘스트 알림은 게임 플레이 중 사용**
```gdscript
# 전투 시작 전
NotificationManager.quest_update("고블린 토벌", "진행 0/10")

# 전투 후
if quest_progress == 10:
    NotificationManager.quest_update("고블린 토벌", "완료!")
```

---

## G_ItemDB

### 아이템 데이터베이스

```gdscript
# 아이템 정보 가져오기
G_ItemDB.DATABASE.get(item_id: String) -> Dictionary

# 아이템 존재 확인
G_ItemDB.DATABASE.has(item_id: String) -> bool
```

**예시**:
```gdscript
# 음식 정보 가져오기
var food_id = "food_ramen"
var food_data = G_ItemDB.DATABASE.get(food_id)
if food_data:
    print(food_data.name)  # "라멘"
    print(food_data.effect)  # "session_max_hp_up"
    print(food_data.value)  # 0.2
```

**데이터 구조**:
```gdscript
{
    "item_id": "food_ramen",
    "name": "라멘",
    "type": "FOOD",
    "price": 300,
    "effect": "session_max_hp_up",  # 효과 종류
    "value": 0.2,  # 효과 값 (20%)
    "emoji": "🍜",
    "desc": "정력 +20%"
}
```

---

## G_ItemManager

### 배틀 아이템 사용

```gdscript
await G_ItemManager.apply_battle_effect(
    item: ItemData,         # 아이템 데이터
    battle_scene: Node      # BattleScene 참조
) -> bool  # 처리 성공 여부
```

**예시**:
```gdscript
# 배틀에서 아이템 사용
var handled = await G_ItemManager.apply_battle_effect(item, self)
if handled:
    battle_ui.update_buff_icons()
```

---

## 🎯 자주 사용하는 패턴

### 플로팅 텍스트 순서대로 표시

```gdscript
# 1. 등급 텍스트 (즉시)
Utils.show_floating_text(target, "엑셀런트!", Vector2(640, 320), Color.GOLD, 70)

# 2. 콤보 텍스트 (동시)
Utils.show_floating_text(target, "+ Combo 5", Vector2(820, 320), Color.GOLD, 50)

# 3. 크리티컬 (0.1초 후)
await get_tree().create_timer(0.1).timeout
Utils.show_floating_text(target, "CRITICAL!!", Vector2(640, 360), Color.GOLD, 80)

# 4. 스탯 증가 (애니메이션 후)
Utils.show_floating_text(target, "기교 +6", Vector2(640, 440), Color.GREEN, 60)

# 5. 쿠폰 알림 (0.2초 후)
await get_tree().create_timer(0.2).timeout
Utils.show_floating_text(target, "⚡ 다음 단련 무료! ⚡", Vector2(640, 480), Color.GOLD, 65)
```

---

### 음식 버프 적용 확인

```gdscript
# 음식 ID 가져오기
var food_id = GameManager.get("session_food_id")
if food_id != "":
    # Item_DB에서 데이터 가져오기
    var food_data = G_ItemDB.DATABASE.get(food_id)
    if food_data:
        match food_data.effect:
            "session_max_hp_up":
                # 정력 증가
                var bonus = food_data.value  # 0.2 = 20%
            "session_tech_up":
                # 기교 증가
                var bonus = food_data.value
            "battle_start_full_tension":
                # 텐션 MAX
                player_tension = 100.0
```

---

### 화면 쉐이크 + 플래시

```gdscript
# 크리티컬 연출
if is_critical:
    # 화이트 플래시
    var white_flash = ColorRect.new()
    white_flash.color = Color.WHITE
    white_flash.modulate.a = 0.0
    white_flash.set_anchors_and_offsets_preset(Control.PRESET_FULL_RECT)
    add_child(white_flash)
    
    var flash_tw = white_flash.create_tween()
    flash_tw.tween_property(white_flash, "modulate:a", 0.95, 0.05)
    flash_tw.tween_property(white_flash, "modulate:a", 0.0, 0.2)
    flash_tw.tween_callback(white_flash.queue_free)
    
    # 강렬한 쉐이크
    Utils.shake_node(cg_sprite, cg_base_pos, 0.3, 35.0)
    
    await get_tree().create_timer(0.3).timeout
```

---

## 📝 주의사항

### ⚠️ 사용하지 말아야 할 것들

1. **GameManager.show_toast()** - 존재하지 않음!
   - ✅ 대신 `NotificationManager.toast()` 사용 (알림)
   - ✅ 또는 `Utils.show_floating_text()` 사용 (즉시 표시)

2. **Restaurant_Menu.gd** - 더 이상 사용 안 함!
   - ✅ 대신 `G_ItemDB.DATABASE` 사용

3. **직접 await 없이 async 함수 호출**
   - ❌ `G_ItemManager.apply_battle_effect(item, scene)`
   - ✅ `await G_ItemManager.apply_battle_effect(item, scene)`

---

**마지막 업데이트**: 2026-02-14  
**작성자**: 제미니쨩 💕
