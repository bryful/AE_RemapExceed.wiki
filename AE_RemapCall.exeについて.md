AE_RemapCall.exeはコンソールコマンドです。 
 
操作のため通常オプションにあるHelpがつけられなかったので、ここにメモ

* AE_RemapCall /call 同じパスにあるAE_RemapExceedを起動させます。
* AE_RemapCall /active 起動しているAE_RemapExceedを最前面にしてアクティブ状態にします。
* AE_RemapCall /exenow AE_RemapExceedが起動しているか標準出力で返します(True or False)
* AE_RemapCall /export 一時ファイルとしてシートを保存します。  
ちゃんと保存されるまで待ちます。保存されたらそのファイルパスを標準出力へ返します。  
  
今のところ実装されているオプションは以上  
実装予定は
* AE_RemapCall /export_layer 選択状態のセルレイヤのみシートを書き出し。あとは /exportと同じ
* AE_RemapCall /import_layer <filename> １レイヤのみのシート情報ファイルを読み込ませる。/exportの逆
  
になります。





