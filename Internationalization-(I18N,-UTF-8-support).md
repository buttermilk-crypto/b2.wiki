# A Worked Example
Based on YouTube views, direct UTF-8 support in properties files is the most searched for feature in Bracket Properties. So here are some worked examples of the kinds of things you can do with version 2.0.

In the earlier work (1.3.6 and below) I tried to make .properties files function as UTF-8 encoded files. After reflection (well, 5 years) I tend to think it is best to leave .properties to mean the ASCII-encoded and unicode escaped format it always was. We can better support internationalization by using explicit UTF-8 encoded files:

    file: app_ja.properties
    email=E\u30e1\u30fc\u30eb
    userid=\u30e6\u30fc\u30b6\u30fcID
    password=\u30d1\u30b9\u30ef\u30fc\u30c9
    login=\u30ed\u30b0\u30a4\u30f3

    file: app_ja.utf8
    email=Eメール
    userid=ユーザーID
    password=パスワード
    login=ログイン



