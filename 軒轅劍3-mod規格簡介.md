軒轅劍3能夠辨認的檔案有兩種方式，一種是*.ext文件，另一種為*.ssmod。
遊戲加載mod的來源，除了用工作坊訂閱，還有一種方法是使用遊戲安裝資料夾中，把mod檔案放進mods資料夾。
mods資料夾建議為mods製作者開發時使用。

* ssmod

    ssmod是多數檔案封裝檔，如果小檔案太多，建議使用。而*.ext為未封裝的狀態，可以使用內附工具SS2Dtool.exe互相轉換。

* ext

　 ext檔是UTF-8格是的本文檔案，定義了一個mod包含的所有必要訊息，這邊以script_index.ext來舉例，用本文編輯來看：

　       * ; mod名稱

　       * MODName swd3 base script

　       * ; mod作者

　       * MODAuthor softstar

　       * ; mod建立或修改日期

　       * MODDate 2021,9,7

　       * ; mod版本號

　       * MODVersion 1,2

　       * ; mod說明，可以換行，以%Q代表說明結束

　       * MODinfo all script.%Q

　       * ; 支持的遊戲版本，例如此mod要求遊戲4.0版才能執行，那就填入4,0，這樣遊戲3.9版會阻止遊戲加載此mod

　       * MODGameVersion 2,3

　       * ; MODsystemMOD 0=非系統用 1=系統用 預設0 除非要改造整個遊戲，不然就是非系統用

　       * MODsystemMOD 1

　       * ; MODbundleSave 0=會記錄在Save 1=不綁save 2=Save會永久要求此MOD

　       * MODbundleSave 1

    之後的內容就是定義mod內所有的檔案。
