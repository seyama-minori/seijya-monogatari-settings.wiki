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
   例：`a1b2c3d4e5f6...abc123.enc` ←この部分が一致するか確認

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

### オンラインツール使用者向け
技術的な詳細に不慣れな方は、以下の手順で確認可能です：

1. `published_settings`で公開される復号済みテキストを確認
2. 内容が論理的に一貫しているか確認
3. 作品との整合性を確認

## 3. 検証の意味

この検証により以下が確認できます：
- 設定が指定日時に確実に存在していた
- 公開された設定内容が後から改変されていない

## 4. 検証例

### ステップ1: ファイル名検証
```
公開されたファイル名: "シュミルとユーカルの関係"
SHA256計算結果: a1b2c3d4e5f6789abc123def456...
encrypted_settingsのファイル: a1b2c3d4e5f6789abc123def456....enc
→ 一致！事前に存在していたことを確認
```

### ステップ2: 内容検証
```
暗号鍵公開: "novel秘密情報シュミルとユーカルの関係_1640995200written by author (c)2025-"
復号結果と published_settings の内容が一致
→ 事前に考えられていた設定であることを確認
```

## 注意事項

- 暗号鍵は`published_settings`で公開されるまで入手できません
- 復号には技術的な知識が必要ですが、一般読者は`published_settings`の内容確認のみで十分です
- ハッシュ値の計算では、文字列の前後にスペースが入らないよう注意してください
- Python環境がない場合は、オンラインのPython実行環境（Google Colabなど）でも実行可能です