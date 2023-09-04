**前言**

Steam版軒轅劍3是基於1999年版的軒轅劍3，大幅改造原始碼為跨平台、寬螢幕版本。
雖然有舊版原始碼，但是許多開發工具已經逸失，像是地圖編輯工具、動畫圖片編輯器等。
這次的改版，只能盡量把原本遊戲資料逆向工程還原成可以編輯的本文以利於改版，但也因此很適合開放mod編輯。
實際上，從原始版在1999年以來，就有許多有心人憑著熱愛而自製mod，並且延伸出新的樂趣，既然如此，若官方一開始就以開放性為主來改版，豈不更好？

因此就有了這個開放式的軒轅劍3。

**軒轅劍3工作坊能做到什麼？**

* 編輯、新增地圖（不完整）

    遊戲本體有內建地圖編輯功能，可以在SS2DConsole.exe按下編輯來啟動編輯功能，但功能沒有完整寫完。

* 修改、新增怪物、戰場等

    解開script_index.ssmod後，可以找到：

       * BattleField.lua                戰鬥配置，可設定背景、音樂、敵人數量與座標

       * BattleFieldBackgroung.lua      戰鬥背景

       * BattleScript.lua               戰鬥流程腳本，所有的戰鬥內事件對話控制

       * GameData_BattleCharData.lua    戰鬥角色數值

* 修改、新增NPC、劇情等
    解開script_index.ssmod後，可以找到：

       * GameData_Char.lua              所有NPC的設定

       * Scene.lua                      劇情腳本

* 修改、新增內部所有的圖形資料

    tsw_index.ssmod內包含了所有的圖形資料，遊戲中使用了兩種圖形副檔名，png與pic，pic是遊戲獨有的圖形格式，可以使用SS2Dtool.exe轉換出來。
    大部分場合，遊戲中僅使用pic圖形格式，若有修改替換，如戰鬥中的物件，也必須使用相同格式的pic檔。


* 增加音樂音效

    music_index.ssmod與snd_index.ssmod內包含了所有的音樂與音效。新增與修改相對單純容易。

* 修改使用的字體

    修改Resource\fontType_index.ext可以更換使用的字型，也可以跟字型檔一起上傳至工作坊

* 修改本文或翻譯

    script_index.ssmod除了腳本，也包含以txt為副檔名的文字檔，txt必須以UTF-8格式保存。　　　　
