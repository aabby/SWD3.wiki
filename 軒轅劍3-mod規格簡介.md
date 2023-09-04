軒轅劍3能夠辨認的檔案有兩種方式，一種是*.ext文件，另一種為*.ssmod。
遊戲加載mod的來源，除了用工作坊訂閱，還有一種方法是使用遊戲安裝資料夾中，把mod檔案放進mods資料夾。
mods資料夾建議為mods製作者開發時使用。

* ssmod

    ssmod是多數檔案封裝檔，如果小檔案太多，建議使用。而*.ext為未封裝的狀態，可以使用內附工具SS2Dtool.exe互相轉換。

* ext

           * ext檔是UTF-8格是的本文檔案，定義了一個mod包含的所有必要訊息，以本文編輯來看：

    `MODName swd3 base script`
MODAuthor softstar
MODDate 2021,9,7
MODVersion 1,2
MODinfo all script.%Q
MODGameVersion 2,3
MODpicture
; MODsystemMOD 0=非系統用 1=系統用 預設0
MODsystemMOD 1
; MODbundleSave 0=會記錄在Save 1=不綁save 2=Save會永久要求此MOD 預設0
MODbundleSave 1
