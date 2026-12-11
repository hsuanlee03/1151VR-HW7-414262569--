//Assets裡的TextMesh Pro檔案太大，拆分後也無法上傳
1.	螢幕截圖
2.	GitHub連結
https://github.com/hsuanlee03/1151VR-HW7-414262569--/tree/main
3.	YouTube連結
https://youtu.be/HWyzrSMhDSo
4.	說明製作流程和相關操作
<GitHub>
1.開啟新的repository並命名
2.在Settings中設定共享
3.將專案儲存進去
<專案開啟>
1.開啟Unity
2.建立3D專案
<基礎環境>
1.匯入素材：將3D模型(Player, coins)拖入Assets
2.調整相機：調整Main Camera的Position，讓玩家能俯瞰整個遊戲畫面
<地板>
1.在Hierarchy新增3D object -> Cube
2.調整Position和Scale
<Player>
1.將Player拖入場景，設定Position和Scale
2.加上Box Collider，將Scale調整到和Player一樣大
3.加上Rigidbody，並取消勾選Use Gravity；勾選Freeze Position的Y、Z，勾選Freeze Rotation的X、Y、Z
4.在Player的textures新增Material並命名，把textures放到Material的Base Map，將設置好的Material掛到Player上
5.撰寫腳本(PlayerController)，掛載到Player上
<coins >
1.將coin放到Hierarchy
2.在coin的textures新增Material並命名，把textures放到Material的Base Map，將設置好的Material掛到coin上
3.加上Sphere Collider，調整到和coin差不多大小，勾選Is Trigger
3.撰寫腳本(ItemController)，掛載到coin上，調整value的值
4.製作成Prefab，將設定好的coin從Hierarchy拖回Project(視窗變成藍色的Prefab)，並刪除場景中的測試物件(coin)，避免遊戲一開始就出現coin
<ItemGenerator>
1.在Hierarchy新增空物件，並命名為ItemGenerator
2.撰寫腳本，掛載到ItemGenerator上，並把藍色的coins Prefab(gold、silver、copper)拖入對應欄位
<GameDirector>
1.在Hierarchy建立兩個UI(TextMeshPro)物件，分別命名為Timertext和Moneytext，調整到畫面右上方
2.在Hierarchy新增空物件，命名為GameDirector後把撰寫好的腳本掛載上去
3.在Inspector將UI的Timertext和Moneytext拖入對應欄位
