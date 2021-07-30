# なでしこ3PHPの開発情報

## プラグインについて

 - `src/plugin_xxx.php`を作成する。
 - `src/convert_php2json.php`を実行してJSONを生成する
   - plugin_xxx.php.json ファイルは phpnakoで読み込んでコンパイルに使う
   - 現在プラグインの動的ロードにはまだ対応していない。
