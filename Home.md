# 設定検証の詳細手順

## 1. ファイル名の検証方法

### 手順
1. `revealed_settings`で公開されたファイル名を確認
   例：「シュミルとユーカルの関係.md」

2. オンラインSHA256ツールでハッシュ値を計算
   - 推奨サイト：https://emn178.github.io/online-tools/sha256.html
   - ファイル名を入力欄に貼り付け
   - 「Hash」ボタンをクリック

3. 計算結果を`encrypted_settings`のファイル名と照合
   例：`a1b2c3d4e5f6...abc123.enc` ←.encを除いたファイル名の部分が一致するか確認

### コマンドライン使用者向け
```bash
echo -n "シュミルとユーカルの関係" | sha256sum
```

## 2. 暗号化ファイルの復号方法

### 必要なもの
- Python 3.x
- cryptographyライブラリ

### インストール
```bash
pip install cryptography
```

### 復号スクリプト
```python
from cryptography.fernet import Fernet
from cryptography.hazmat.primitives import hashes
from cryptography.hazmat.primitives.kdf.pbkdf2 import PBKDF2HMAC
import base64

def decrypt_file(encrypted_file_path, password):
    # 暗号鍵の生成（暗号化時と同じ方法）
    salt = b'novel_encryption_salt_2025'
    kdf = PBKDF2HMAC(
        algorithm=hashes.SHA256(),
        length=32,
        salt=salt,
        iterations=100000,
    )
    key = base64.urlsafe_b64encode(kdf.derive(password.encode('utf-8')))
    fernet = Fernet(key)
    
    # ファイルを読み込み・復号
    with open(encrypted_file_path, 'rb') as f:
        encrypted_data = f.read()
    
    decrypted_data = fernet.decrypt(encrypted_data)
    return decrypted_data.decode('utf-8')

# 使用例
password = "公開された暗号鍵"  # published_settingsで公開される
result = decrypt_file("a1b2c3d4e5f6...abc123.enc", password)
print(result)
```

### 使用方法
1. 上記のスクリプトを`decrypt.py`として保存
2. `published_settings`で暗号鍵が公開されたら、スクリプト内の`password`を更新
3. 復号したい`.enc`ファイルと同じディレクトリでスクリプトを実行

```bash
python decrypt.py
```

### 暗号鍵の取得方法
`encrypted_keys`ディレクトリから対応する`.key`ファイルを開いて暗号鍵を取得します：

```bash
# 例：シュミルとユーカルの関係の暗号鍵を確認
cat encrypted_keys/シュミルとユーカルの関係.key
```

出力例：
```
novel秘密情報シュミルとユーカルの関係_1640995200written by author (c)2025-
```

### 暗号鍵の取得方法
`encrypted_keys`ディレクトリから対応する`.key`ファイルを開いて暗号鍵を取得します：

```bash
# 例：シュミルとユーカルの関係の暗号鍵を確認
cat encrypted_keys/シュミルとユーカルの関係.key
```

出力例：
```
novel秘密情報シュミルとユーカルの関係_1640995200written by 瀬山みのり (c)2025-
```


### オンラインツール使用者向け
技術的な詳細に不慣れな方は、以下の手順で確認可能です：

1. `published_settings`で公開される設定内容を確認
2. 内容が論理的に一貫しているか確認
3. 作品との整合性を確認

## 3. 完全な検証手順

### ステップ1: ファイル名検証
1. `revealed_settings/シュミルとユーカルの関係.md`で設定の存在を確認
2. ファイル名「シュミルとユーカルの関係」のSHA256を計算
3. `encrypted_settings`内の対応するハッシュファイルを特定

### ステップ2: 内容検証
1. `published_settings/シュミルとユーカルの関係.md`で設定内容を確認
2. `encrypted_keys/シュミルとユーカルの関係.key`から暗号鍵を取得
3. 暗号鍵を使って対応する`.enc`ファイルを復号
4. 復号結果と`published_settings`の内容を比較

### ステップ3: 整合性確認
1. 復号した内容と公開設定が完全に一致することを確認
2. GitHubのコミット履歴で`.enc`ファイルの作成日時を確認し、事前に設定が存在していたことを確認

## 4. 検証例

### ファイル名検証の例
```
公開されたファイル名: "シュミルとユーカルの関係"
SHA256計算結果: a1b2c3d4e5f6789abc123def456...
encrypted_settingsのファイル: a1b2c3d4e5f6789abc123def456....enc
→ 一致！事前に存在していたことを確認
```

### 内容検証の例
```
暗号鍵（encrypted_keys/シュミルとユーカルの関係.key）:
"novel秘密情報シュミルとユーカルの関係_1640995200written by author (c)2025-"

復号結果とpublished_settings/シュミルとユーカルの関係.mdが一致
→ 事前に考えられていた設定であることを確認
```

## 5. トラブルシューティング

### よくある問題
1. **ハッシュが一致しない**: ファイル名に余分なスペースが含まれていないか確認
2. **復号に失敗**: 暗号鍵ファイルの改行文字を除去してください（`.strip()`使用）
3. **Python環境がない**: Google ColabやRepl.itなどのオンライン環境も利用可能

### 注意事項
- 復号には技術的な知識が必要ですが、一般読者は`published_settings`の内容確認のみで十分です
- 検証はあくまで任意であり、作品を楽しむ上で必須ではありません
- 暗号鍵は`published_settings`で設定が公開されるまで取得できません
- ハッシュ値の計算では、文字列の前後にスペースが入らないよう注意してください
- Python環境がない場合は、オンラインのPython実行環境（Google Colabなど）でも実行可能です