## STEP 1 — V0.1 建立遊戲地圖
<img width="1320" height="685" alt="image" src="https://github.com/user-attachments/assets/8ae2e55f-38a3-4f44-81fe-a1a2f0f2d98c" />

二、Python 程式碼
請開啟 Google Colab，建立新的程式碼儲存格，並輸入以下程式碼：

MINE WORLD - Version 0.1
建立遊戲地圖

ROWS = 5
COLS = 5

board = [[0 for c in range(COLS)]
         for r in range(ROWS)]

print("MINE WORLD")
print("踩地雷世界")
print("---------------")

for row in board:
    print(row)

<img width="1320" height="991" alt="image" src="https://github.com/user-attachments/assets/49e409c5-8983-4b06-976d-ab0594d14456" />

<img width="1320" height="1099" alt="image" src="https://github.com/user-attachments/assets/59010941-b9a2-4406-afdb-383f20fba1ac" />

<img width="1320" height="945" alt="image" src="https://github.com/user-attachments/assets/4367b71e-d220-4a54-b2f6-f7d11319740c" />

<img width="1320" height="918" alt="image" src="https://github.com/user-attachments/assets/1d489409-1554-43b4-8fa2-f200aa607037" />

<img width="1320" height="537" alt="image" src="https://github.com/user-attachments/assets/c767e97c-bd12-4048-aa21-48b18dd2e024" />

<img width="1320" height="680" alt="image" src="https://github.com/user-attachments/assets/5ee4f56a-c4f8-4c1e-a4ca-a08396fbd3ca" />


## STEP 2 — V0.2 隨機生成地雷

<img width="1320" height="842" alt="image" src="https://github.com/user-attachments/assets/216dd7ae-396c-4e8e-85ec-b2cb8559bf74" />

MINE WORLD - Version 0.2
隨機生成地雷

import random

MINE_COUNT = 3

board = [[0 for c in range(COLS)]
         for r in range(ROWS)]

mines = set()

while len(mines) < MINE_COUNT:
    r = random.randrange(ROWS)
    c = random.randrange(COLS)
    mines.add((r, c))

for r, c in mines:
    board[r][c] = -1

print("MINE WORLD - Version 0.2")
print("地雷位置:", mines)
print("----------------")

for row in board:
    print(row)

<img width="1320" height="1247" alt="image" src="https://github.com/user-attachments/assets/5732adc4-d69c-4d87-a733-4593f1d1a63a" />

<img width="1320" height="1017" alt="image" src="https://github.com/user-attachments/assets/45477b12-10e0-4aef-8036-58a32f2c0917" />

<img width="1320" height="892" alt="image" src="https://github.com/user-attachments/assets/254b3dc8-d8bf-4ec5-b25a-1a10fd1e4146" />

<img width="1320" height="884" alt="image" src="https://github.com/user-attachments/assets/8e8aa361-66c4-4334-b242-3a8be57338c9" />

<img width="1320" height="721" alt="image" src="https://github.com/user-attachments/assets/5696cc08-9573-487f-8aa1-824d4c77d275" />

<img width="1320" height="918" alt="image" src="https://github.com/user-attachments/assets/2f093e2f-5d15-49aa-a8f4-21d382d18bf5" />

<img width="1320" height="1502" alt="image" src="https://github.com/user-attachments/assets/7d7d4399-fef3-4a6c-b840-d83523ef46fe" />

<img width="1320" height="1501" alt="image" src="https://github.com/user-attachments/assets/ff6d5489-9f49-49ec-812a-433ede2d22e1" />


## STEP 3 — V0.3 計算周圍地雷數量

<img width="1320" height="846" alt="image" src="https://github.com/user-attachments/assets/bf1b29a5-65a0-4cab-a3db-2a9ebc7e7380" />

MINE WORLD - Version 0.3
計算周圍地雷數量

def count_mines(r, c):
    count = 0

    for dr in range(-1, 2):
        for dc in range(-1, 2):

            if dr == 0 and dc == 0:
                continue

            nr = r + dr
            nc = c + dc

            if 0 <= nr < ROWS and 0 <= nc < COLS:
                if board[nr][nc] == -1:
                    count += 1

    return count

for r in range(ROWS):
    for c in range(COLS):
        if board[r][c] != -1:
            board[r][c] = count_mines(r, c)

print("MINE WORLD - Version 0.3")
print("----------------")

for row in board:
    print(row)

<img width="1320" height="1119" alt="image" src="https://github.com/user-attachments/assets/0a4795d6-bbc1-4d28-b6a8-fdd13ae34d2b" />

<img width="1320" height="1106" alt="image" src="https://github.com/user-attachments/assets/36fd4016-2cc5-44c8-8346-483bfb530586" />

<img width="1320" height="1687" alt="image" src="https://github.com/user-attachments/assets/eb30252d-dfd2-4855-8815-03b5295bc0ff" />

<img width="1320" height="971" alt="image" src="https://github.com/user-attachments/assets/8afb1cda-8440-4cf6-b0e2-4fe82bc7bb54" />

<img width="1320" height="1198" alt="image" src="https://github.com/user-attachments/assets/4dca1022-b10b-4d24-8120-637df4614d65" />

<img width="1320" height="866" alt="image" src="https://github.com/user-attachments/assets/7ff02495-9c0f-4b81-939d-8ac8c4260267" />

<img width="1320" height="948" alt="image" src="https://github.com/user-attachments/assets/815c4ca2-532f-4315-8250-1c4673d1ccbe" />

<img width="1320" height="1662" alt="image" src="https://github.com/user-attachments/assets/723d9ef6-8913-4a74-9ef6-2da695ce97c6" />

<img width="1320" height="1141" alt="image" src="https://github.com/user-attachments/assets/0b1495a8-3636-4245-90cb-0a636d817524" />


## STEP 4 — V0.4 深度優先搜尋（DFS）

<img width="1320" height="559" alt="image" src="https://github.com/user-attachments/assets/7b3afc10-7cba-478e-afcb-1b80dcd0a278" />

<img width="1320" height="330" alt="image" src="https://github.com/user-attachments/assets/94a41e9b-1f61-4360-8209-d8c747f9ef10" />

MINE WORLD - Version 0.4
深度優先搜尋 DFS

revealed = set()

def reveal(r, c):

    if not (0 <= r < ROWS and 0 <= c < COLS):
        return

    if (r, c) in revealed:
        return

    if board[r][c] == -1:
        return

    revealed.add((r, c))

    if board[r][c] == 0:
        for dr in range(-1, 2):
            for dc in range(-1, 2):
                if dr != 0 or dc != 0:
                    reveal(r + dr, c + dc)

def show_board():
    for r in range(ROWS):
        for c in range(COLS):
            if (r, c) in revealed:
                print(board[r][c], end=" ")
            else:
                print("■", end=" ")
        print()

reveal(4, 0)

print("MINE WORLD - Version 0.4")
print("----------------")
show_board()
print("已開啟格子:", len(revealed))

<img width="1320" height="1129" alt="image" src="https://github.com/user-attachments/assets/8f84934d-8ff6-4094-b19b-b535ba698f3c" />

<img width="1320" height="1333" alt="image" src="https://github.com/user-attachments/assets/1030e5cd-c6b3-4f0e-85c6-18906a5d2896" />

<img width="1320" height="715" alt="image" src="https://github.com/user-attachments/assets/43c41b53-2842-458c-9156-56d94cebf787" />

<img width="1320" height="1484" alt="image" src="https://github.com/user-attachments/assets/66487c62-8c84-4744-8f34-08741fa4ac32" />

<img width="1320" height="889" alt="image" src="https://github.com/user-attachments/assets/e7cd7b52-41ba-4aaa-9d7c-27c1cf574458" />

<img width="1320" height="1240" alt="image" src="https://github.com/user-attachments/assets/9d6d7aee-311a-4f75-a82e-fdadccd158e0" />

<img width="1320" height="750" alt="image" src="https://github.com/user-attachments/assets/4965aa36-4531-43b4-96aa-8b75d1ce66e8" />

<img width="1320" height="1534" alt="image" src="https://github.com/user-attachments/assets/b2b68e00-040c-48ff-9f6f-0817f4ca0b11" />

<img width="1320" height="1332" alt="image" src="https://github.com/user-attachments/assets/2003d1e3-9895-489b-8fca-5c11468251a6" />


## STEP 5 — V0.5 有限狀態機（FSM）

<img width="1320" height="808" alt="image" src="https://github.com/user-attachments/assets/61f45dac-5550-445a-a547-3bbfef16753c" />

<img width="1320" height="1361" alt="image" src="https://github.com/user-attachments/assets/1f08b9b8-1ac4-43bf-a9f7-ceffacaddc42" />

MINE WORLD - Version 0.5
遊戲狀態機

game_state = "READY"

def start_game():
    global game_state

    revealed.clear()
    game_state = "PLAYING"
    print("遊戲開始！")

def play(r, c):
    global game_state

    if game_state != "PLAYING":
        print("請先開始遊戲！")
        return

    if not (0 <= r < ROWS and 0 <= c < COLS):
        print("座標超出範圍！")
        return

    if board[r][c] == -1:
        game_state = "LOST"
        print("遊戲失敗！")
        return

    reveal(r, c)

    if len(revealed) == ROWS * COLS - MINE_COUNT:
        game_state = "WON"
        print("恭喜你獲勝！")

    show_board()

def restart_game():
    start_game()

print("MINE WORLD - Version 0.5")

start_game()
play(4, 0)

print("遊戲狀態:", game_state)
print("已開啟格子:", len(revealed))

<img width="1320" height="1100" alt="image" src="https://github.com/user-attachments/assets/02578e01-b151-4701-8276-8f06f7b8f348" />

<img width="1320" height="982" alt="image" src="https://github.com/user-attachments/assets/8fd4b693-199b-4c94-b310-e8d20031022b" />

<img width="1320" height="820" alt="image" src="https://github.com/user-attachments/assets/253b1cd9-a02c-45f4-93e3-70879065b687" />

<img width="1320" height="724" alt="image" src="https://github.com/user-attachments/assets/e035681e-aecf-42f0-a888-df3bf7277479" />

<img width="1320" height="858" alt="image" src="https://github.com/user-attachments/assets/47be8598-881d-428b-937d-fc91eba02995" />

<img width="1320" height="1553" alt="image" src="https://github.com/user-attachments/assets/a596005b-61a2-4787-8ca9-1fb0c8b26bde" />

<img width="1320" height="706" alt="image" src="https://github.com/user-attachments/assets/b238deb7-4a38-45cb-9bcb-260194a459eb" />

<img width="1320" height="1230" alt="image" src="https://github.com/user-attachments/assets/79f5f27a-92b6-427d-a696-227b4854be9e" />


## STEP 6 — V0.6 遊戲介面設計（GUI）

<img width="1320" height="539" alt="image" src="https://github.com/user-attachments/assets/70a139f0-7741-47bb-b2dd-6014b9a7d96c" />

<img width="1320" height="548" alt="image" src="https://github.com/user-attachments/assets/6627b419-8913-4e38-998e-304e0c40da02" />

MINE WORLD - Version 0.6
遊戲介面設計

import random
import ipywidgets as widgets
from IPython.display import display

title = widgets.HTML("""
<div style="background:#292139;
            color:#F5DDA0;
            padding:15px;
            text-align:center;
            font-family:monospace;">
<h1>MINE WORLD</h1>
<h3>踩地雷世界</h3>
PIXEL EDITION - V0.6
</div>
""")

status = widgets.HTML()
buttons = {}

restart = widgets.Button(
    description="開始 / 重新開始",
    button_style="info",
    layout=widgets.Layout(width="260px")
)

restart.style.button_color = "#876BB0"


# 更新遊戲介面
def update_ui():

    status.value = (
        f"<b>遊戲狀態: {game_state}</b><br>"
        f"地雷數量: {MINE_COUNT}<br>"
        f"已開啟格子: {len(revealed)}/"
        f"{ROWS * COLS - MINE_COUNT}"
    )

    for (r, c), btn in buttons.items():

        if game_state == "LOST" and board[r][c] == -1:
            btn.description = "✕"
            btn.style.button_color = "#B46469"

        elif (r, c) in revealed:
            btn.description = str(board[r][c])
            btn.style.button_color = "#B4A4CF"

        else:
            btn.description = "■"
            btn.style.button_color = "#725B9E"

        btn.disabled = (
            game_state != "PLAYING"
            or (r, c) in revealed
        )


# 點擊格子
def on_cell_click(r, c):
    play(r, c)
    update_ui()


# 重新生成遊戲
def new_game(b=None):
    global board, mines

    board = [[0 for c in range(COLS)]
             for r in range(ROWS)]

    mines = set()

    while len(mines) < MINE_COUNT:
        r = random.randrange(ROWS)
        c = random.randrange(COLS)
        mines.add((r, c))

    for r, c in mines:
        board[r][c] = -1

    for r in range(ROWS):
        for c in range(COLS):
            if board[r][c] != -1:
                board[r][c] = count_mines(r, c)

    start_game()
    update_ui()


# 建立遊戲按鈕
grid_rows = []

for r in range(ROWS):
    row_buttons = []

    for c in range(COLS):

        btn = widgets.Button(
            description="■",
            layout=widgets.Layout(
                width="48px",
                height="48px"
            )
        )

        btn.on_click(
            lambda b, r=r, c=c:
            on_cell_click(r, c)
        )

        buttons[(r, c)] = btn
        row_buttons.append(btn)

    grid_rows.append(widgets.HBox(row_buttons))


# 連結重新開始按鈕
restart.on_click(new_game)

game_state = "READY"
revealed.clear()


# 顯示完整遊戲
display(widgets.VBox([
    title,
    status,
    *grid_rows,
    restart
]))

update_ui()

<img width="1320" height="1111" alt="image" src="https://github.com/user-attachments/assets/d3d78efb-8801-4801-8f89-78b863994fa3" />

<img width="1320" height="1106" alt="image" src="https://github.com/user-attachments/assets/fe751e2e-162d-4960-9c2a-1317987ea8cd" />

<img width="1320" height="1116" alt="image" src="https://github.com/user-attachments/assets/19fc1718-035e-455e-ba71-21d040baaf3d" />

<img width="1320" height="1452" alt="image" src="https://github.com/user-attachments/assets/2d6554a6-c408-48a8-b2df-e7b56749ea92" />

<img width="1320" height="1726" alt="image" src="https://github.com/user-attachments/assets/fece9b3f-ce29-4cdc-8353-ebd4ac632045" />

<img width="1320" height="846" alt="image" src="https://github.com/user-attachments/assets/e85290ec-2d66-482e-aa4c-716f327558b0" />


## STEP 7 — V0.7 測試與除錯（Testing & Debugging）

<img width="1320" height="1312" alt="image" src="https://github.com/user-attachments/assets/80597d51-d694-423a-ba09-64e8c9e77290" />

<img width="1320" height="252" alt="image" src="https://github.com/user-attachments/assets/ca0746f6-71f8-4280-b9ca-2e0b82275576" />

MINE WORLD - Version 0.7
測試與除錯

def start_game():
    global game_state

    revealed.clear()
    game_state = "PLAYING"


def play(r, c):
    global game_state

    if game_state != "PLAYING":
        return

    if not (0 <= r < ROWS and 0 <= c < COLS):
        return

    if (r, c) in revealed:
        return

    if board[r][c] == -1:
        game_state = "LOST"
        return

    reveal(r, c)

    if len(revealed) == ROWS * COLS - MINE_COUNT:
        game_state = "WON"


print("V0.7 更新完成！")

<img width="1320" height="1050" alt="image" src="https://github.com/user-attachments/assets/e12bacfd-91d7-45b3-8743-c777605c3700" />

<img width="1320" height="909" alt="image" src="https://github.com/user-attachments/assets/1c85d626-9058-4031-ad9e-11674acd662c" />

<img width="1320" height="959" alt="image" src="https://github.com/user-attachments/assets/0adce855-950a-4f98-afdc-ef72f3e2bc1b" />

<img width="1320" height="595" alt="image" src="https://github.com/user-attachments/assets/a7e66fad-37fa-44f7-a71c-343f569184a8" />

MINE WORLD - Automatic Testing

def test_game():

    # 測試開始遊戲
    start_game()
    assert game_state == "PLAYING"
    print("PASS - 開始遊戲")

    # 測試無效座標
    play(-1, 0)
    assert len(revealed) == 0
    print("PASS - 座標範圍檢查")

    # 測試遊戲失敗
    r, c = next(iter(mines))
    play(r, c)
    assert game_state == "LOST"
    print("PASS - 遊戲失敗")

    # 測試重新開始
    start_game()
    assert len(revealed) == 0
    assert game_state == "PLAYING"
    print("PASS - 重新開始")

    # 測試遊戲勝利
    for r in range(ROWS):
        for c in range(COLS):
            if board[r][c] != -1:
                play(r, c)

    assert game_state == "WON"
    print("PASS - 遊戲勝利")

    new_game()

test_game()

<img width="1320" height="374" alt="image" src="https://github.com/user-attachments/assets/c5a69e81-5334-4adf-863f-a58ab428638e" />

<img width="1320" height="1441" alt="image" src="https://github.com/user-attachments/assets/ecbfd874-20e1-4410-a350-c7ce4c9a6759" />

<img width="1320" height="466" alt="image" src="https://github.com/user-attachments/assets/c6ade347-8849-4518-98da-09d36a66e8ec" />

<img width="1320" height="1501" alt="image" src="https://github.com/user-attachments/assets/f78dbfd1-10da-48e4-977f-7851b90d1b9a" />


## STEP 8 — V1.0 完整遊戲版本

<img width="1320" height="804" alt="image" src="https://github.com/user-attachments/assets/a26bc0ac-a840-4c30-8665-ae216de64c38" />

<img width="1320" height="1006" alt="image" src="https://github.com/user-attachments/assets/433450d7-7095-4ee1-99f8-d93aa1483a94" />
<img width="1320" height="1565" alt="image" src="https://github.com/user-attachments/assets/c04b4328-8d7c-42de-8c2c-f902a723b313" />

<img width="1320" height="619" alt="image" src="https://github.com/user-attachments/assets/358744f6-5a9e-4c5b-b0a3-50707010fe4d" />

<img width="1320" height="484" alt="image" src="https://github.com/user-attachments/assets/4e0c5788-a41e-4fa2-8730-fb8e5523e1f0" />

=====================================
MINE WORLD - VERSION 1.0
踩地雷世界 - PIXEL EDITION
Python × 離散數學
=====================================

import random
import time
import asyncio
import ipywidgets as widgets
from IPython.display import display


def build_game():

    # 1. 遊戲難度設定
    LEVELS = {
        "初級 Easy": (5, 5, 3),
        "中級 Normal": (7, 7, 8),
        "高級 Hard": (9, 9, 15)
    }

    s = {}
    records = []
    timer_task = None
    buttons = {}

    # 2. 遊戲介面
    title = widgets.HTML("""
    <div style="background:#292139;
    color:#F5DDA0;padding:20px;
    text-align:center;font-family:monospace;">
    <h1>MINE WORLD</h1>
    <h3>踩地雷世界</h3>
    PIXEL EDITION V1.0
    </div>
    """)

    level = widgets.Dropdown(
        options=list(LEVELS),
        description="難度："
    )

    status = widgets.HTML()

    progress = widgets.IntProgress(
        value=0,
        min=0,
        max=100,
        description="進度：",
        bar_style="success"
    )

    grid = widgets.VBox()

    restart = widgets.Button(
        description="開始 / 重新開始",
        layout=widgets.Layout(width="100%")
    )
    restart.style.button_color = "#876BB0"

    flag_mode = widgets.ToggleButton(
        description="旗標模式",
        icon="flag"
    )

    developer = widgets.Checkbox(
        value=False,
        description="開發者模式"
    )

    record_button = widgets.ToggleButton(
        description="遊戲紀錄",
        icon="trophy"
    )

    dev_info = widgets.HTML()
    record_info = widgets.HTML()

    rules = widgets.HTML("""
    <details>
    <summary>遊戲玩法</summary>
    <p>1. 點擊格子找出安全區域。</p>
    <p>2. 數字代表周圍地雷的數量。</p>
    <p>3. 使用旗標標記可疑位置。</p>
    <p>4. 開啟所有安全格子即可獲勝。</p>
    </details>
    """)

    # 3. 鄰接關係 Adjacency Relation
    def neighbors(r, c):
        for dr in [-1, 0, 1]:
            for dc in [-1, 0, 1]:

                if dr == 0 and dc == 0:
                    continue

                nr, nc = r + dr, c + dc

                if (0 <= nr < s["rows"]
                    and 0 <= nc < s["cols"]):
                    yield nr, nc

    def count_mines(r, c):
        return sum(
            p in s["mines"]
            for p in neighbors(r, c)
        )

    # 4. 深度優先搜尋 DFS
    def reveal(r, c):

        stack = [(r, c)]

        while stack:
            nr, nc = stack.pop()
            p = (nr, nc)

            if p in s["revealed"]:
                continue

            if p in s["flags"]:
                continue

            if p in s["mines"]:
                continue

            s["revealed"].add(p)

            if s["board"][nr][nc] == 0:
                stack.extend(neighbors(nr, nc))

    # 5. 即時計時器
    def elapsed_time():

        if s["start_time"] is None:
            return 0

        current = s["end_time"]

        if current is None:
            current = time.monotonic()

        return int(current - s["start_time"])

    async def timer_loop():

        while s["game_state"] == "PLAYING":
            await asyncio.sleep(1)

            if s["game_state"] == "PLAYING":
                update_status()

    def stop_timer():
        nonlocal timer_task

        if timer_task is not None:
            timer_task.cancel()
            timer_task = None

    def start_timer():
        nonlocal timer_task

        stop_timer()
        timer_task = asyncio.get_running_loop().create_task(
            timer_loop()
        )

    # 6. 遊戲狀態機 FSM
    def play(r, c):

        p = (r, c)

        if s["game_state"] != "PLAYING":
            return

        if p in s["revealed"]:
            return

        if flag_mode.value:

            if p in s["flags"]:
                s["flags"].remove(p)

            elif len(s["flags"]) < s["mine_count"]:
                s["flags"].add(p)

            update_ui()
            return

        if p in s["flags"]:
            return

        if s["start_time"] is None:
            s["start_time"] = time.monotonic()
            start_timer()

        if p in s["mines"]:
            s["game_state"] = "LOST"

        else:
            reveal(r, c)

            if len(s["revealed"]) == s["safe_total"]:
                s["game_state"] = "WON"

        if s["game_state"] in ["WON", "LOST"]:

            s["end_time"] = time.monotonic()
            stop_timer()

            records.append({
                "難度": level.value,
                "結果": s["game_state"],
                "分數": len(s["revealed"]) * 10,
                "時間": elapsed_time()
            })

        update_ui()

    # 7. 更新遊戲狀態
    def update_status():

        opened = len(s["revealed"])
        elapsed = elapsed_time()
        score = opened * 10

        messages = {
            "PLAYING": "遊戲進行中",
            "WON": "恭喜你！遊戲勝利！",
            "LOST": "GAME OVER - 遊戲失敗"
        }

        status.value = f"""
        <div style="background:#392C50;
        color:#F5DDA0;padding:12px;">
        <b>{messages[s["game_state"]]}</b><br>
        地雷：{s["mine_count"]}<br>
        旗標：{len(s["flags"])}/{s["mine_count"]}<br>
        時間：{elapsed//60:02d}:{elapsed%60:02d}<br>
        分數：{score}<br>
        已開啟：{opened}/{s["safe_total"]}
        </div>
        """

        progress.value = int(
            opened / s["safe_total"] * 100
        )

    # 8. 更新遊戲畫面
    def update_ui():

        update_status()

        for p, btn in buttons.items():

            r, c = p

            btn.disabled = (
                s["game_state"] != "PLAYING"
                or p in s["revealed"]
            )

            if (s["game_state"] == "LOST"
                and p in s["mines"]):

                btn.description = "✖"
                btn.style.button_color = "#B46469"

            elif p in s["revealed"]:

                n = s["board"][r][c]
                btn.description = str(n) if n else ""
                btn.style.button_color = "#BAA8D6"

            elif p in s["flags"]:

                btn.description = "⚑"
                btn.style.button_color = "#AA854F"

            else:

                btn.description = "■"
                btn.style.button_color = "#725B9E"

        update_developer()
        update_records()

    # 9. 開發者模式
    def update_developer(change=None):

        if not developer.value:
            dev_info.value = ""
            return

        matrix = "\\n".join(
            " ".join(f"{v:2}" for v in row)
            for row in s["board"]
        )

        dev_info.value = f"""
        <div style="background:#292139;
        color:#E6D5FF;padding:15px;">
        <h3>DEVELOPER MODE</h3>

        <b>1. 二維矩陣 Matrix</b>
        <pre>{matrix}</pre>

        <b>2. 集合 Set</b><br>
        地雷座標：{sorted(s["mines"])}<br>
        已開啟：{sorted(s["revealed"])}<br>
        旗標：{sorted(s["flags"])}<br><br>

        <b>3. 鄰接關係 Adjacency</b><br>
        最多八個相鄰格子<br><br>

        <b>4. 深度優先搜尋 DFS</b><br>
        已搜尋格子：{len(s["revealed"])}<br><br>

        <b>5. 有限狀態機 FSM</b><br>
        {s["game_state"]}
        </div>
        """

    # 10. 遊戲紀錄
    def update_records(change=None):

        if not record_button.value:
            record_info.value = ""
            return

        text = "<h3>遊戲紀錄</h3>"

        if not records:
            text += "目前沒有紀錄"

        for i, record in enumerate(records, 1):

            text += (
                f"{i}. {record['難度']} | "
                f"{record['結果']} | "
                f"{record['分數']} 分 | "
                f"{record['時間']} 秒<br>"
            )

        record_info.value = text

    # 11. 建立新遊戲
    def new_game(change=None):

        stop_timer()

        rows, cols, mine_count = LEVELS[level.value]

        positions = [
            (r, c)
            for r in range(rows)
            for c in range(cols)
        ]

        s.update({
            "rows": rows,
            "cols": cols,
            "mine_count": mine_count,
            "safe_total": rows * cols - mine_count,
            "mines": set(random.sample(
                positions, mine_count
            )),
            "revealed": set(),
            "flags": set(),
            "game_state": "PLAYING",
            "start_time": None,
            "end_time": None
        })

        # 建立二維矩陣
        s["board"] = [
            [0 for c in range(cols)]
            for r in range(rows)
        ]

        for r in range(rows):
            for c in range(cols):

                if (r, c) in s["mines"]:
                    s["board"][r][c] = -1

                else:
                    s["board"][r][c] = count_mines(r, c)

        buttons.clear()
        grid_rows = []

        for r in range(rows):

            row_buttons = []

            for c in range(cols):

                btn = widgets.Button(
                    description="■",
                    layout=widgets.Layout(
                        width="auto",
                        min_width="0px",
                        height="38px",
                        flex="1 1 0%",
                        margin="1px"
                    )
                )

                btn.on_click(
                    lambda b, r=r, c=c: play(r, c)
                )

                buttons[(r, c)] = btn
                row_buttons.append(btn)

            grid_rows.append(
                widgets.HBox(
                    row_buttons,
                    layout=widgets.Layout(width="100%")
                )
            )

        grid.children = tuple(grid_rows)

        flag_mode.value = False
        update_ui()

    # 12. 按鈕事件
    restart.on_click(new_game)
    level.observe(new_game, names="value")

    developer.observe(
        update_developer,
        names="value"
    )

    record_button.observe(
        update_records,
        names="value"
    )

    new_game()

    display(widgets.VBox([
        title,
        level,
        status,
        progress,
        grid,
        restart,
        flag_mode,
        rules,
        record_button,
        record_info,
        developer,
        dev_info
    ], layout=widgets.Layout(
        width="100%",
        max_width="500px"
    )))

    return stop_timer


# 避免重複執行時留下舊計時器
if callable(globals().get("mine_world_stop_v10")):
    mine_world_stop_v10()

mine_world_stop_v10 = build_game()

<img width="1320" height="995" alt="image" src="https://github.com/user-attachments/assets/7e235eb6-d2a0-4a88-b2c8-de44a75e2033" />
<img width="1320" height="1248" alt="image" src="https://github.com/user-attachments/assets/d692e4e2-48e4-46de-be8d-3f49b5fafac1" />
<img width="1320" height="1096" alt="image" src="https://github.com/user-attachments/assets/1d1763f5-ebf5-4bb1-8d6c-ba45bc7d9da1" />
<img width="1320" height="942" alt="image" src="https://github.com/user-attachments/assets/0146418b-29f8-499c-aaf3-fe5b4e7e310c" />

<img width="1320" height="959" alt="image" src="https://github.com/user-attachments/assets/1ac0cf76-d14f-473b-8c3d-30f09817ae82" />

<img width="1320" height="928" alt="image" src="https://github.com/user-attachments/assets/e851ffab-b3c4-431e-aeb9-841eab1d58f6" />

<img width="1320" height="1409" alt="image" src="https://github.com/user-attachments/assets/9e2c2b01-4593-4d37-87a9-00fa4fa9480c" />













