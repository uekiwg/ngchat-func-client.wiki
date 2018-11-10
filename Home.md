[ngchat](https://github.com/uekiwg/ngchat/wiki) と連携するCloud Functions を呼び出す

* 事前準備
1. Azure Speech Servicesのトライアルを有効化し、エンドポイント、キーを取得する。  
　https://docs.microsoft.com/ja-jp/azure/cognitive-services/  

2. config_azure.json へエンドポイント、キーを設定する。  

3. config_firebase.json へAPIキー、認証メールアドレス(Firebaseアカウント)、FunctionsのURLを設定する。  

4. 依存ライブラリのインストール  
  `pip install requests`  
  `pip install pyrebase`  
  ※UnicodeDecodeError: 'cp932' codec can't decode byte 0x93 in position 502: illegal multibyte sequence
    エラーが発生する場合、インストールモジュールをダウンロードして、setup.pyを修正 
      pip download pyrebase
      7Zipでjws-0.1.3.tar.gz\jws-0.1.3.tar\jws-0.1.3\setup.py を開き  
        `return open(os.path.join(os.path.dirname(__file__), fname)).read()` を  
        `return open(os.path.join(os.path.dirname(__file__), fname),encoding="UTF-8").read()` に変更  
      `pip install jws-0.1.3.tar.gz`  
      `pip install pyrebase`  

* 起動方法  
`python3 main.py`

※Windows環境で No module named 'Crypto' エラーとなったら  
  C:\Program Files\Python37\Lib\site-packages\crypto を Cryptoに変更
