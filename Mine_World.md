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












































