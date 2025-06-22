# 設定検証の詳細手順

## 1. ファイル名の検証方法

### 手順
1. `revealed_settings`で公開されたファイル名を確認
   例：「アルスがラナーン城に触れた後にたどり着いた年@2025-F6CCA1B7-030C-0024-A414-1322368FFE3A.txt」

2. オンラインSHA256ツールでハッシュ値を計算
   - 推奨サイト：https://emn178.github.io/online-tools/sha256.html
   - ファイル名を入力欄に貼り付け
   - 「Hash」ボタンをクリック

3. 計算結果を`encrypted_settings`のファイル名と照合
   例：`3f07390e65c420dd9c37ae30f91a11782462f66163a034677a3672799119de5a.enc` ←拡張子を除く部分が一致するか確認

### コマンドライン使用者向け
```bash
echo -n "アルスがラナーン城に触れた後にたどり着いた年@2025-F6CCA1B7-030C-0024-A414-1322368FFE3A.txt" | sha256sum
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
#!/usr/bin/env python3
# -*- coding: utf-8 -*-
"""
Novel Settings Decryption Tool
暗号化された設定ファイルの復号ツール
"""

import sys
import argparse
from cryptography.fernet import Fernet
from cryptography.hazmat.primitives import hashes
from cryptography.hazmat.primitives.kdf.pbkdf2 import PBKDF2HMAC
import base64

def decrypt_file(encrypted_file_path, password):
    """暗号化ファイルを復号する"""
    try:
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
    
    except FileNotFoundError:
        print(f"Error: ファイル '{encrypted_file_path}' が見つかりません")
        return None
    except Exception as e:
        print(f"Error: 復号に失敗しました - {str(e)}")
        return None

def load_key_from_file(key_file_path):
    """暗号鍵ファイルから鍵を読み込む"""
    try:
        with open(key_file_path, 'r', encoding='utf-8') as f:
            return f.read().strip()
    except FileNotFoundError:
        print(f"Error: 鍵ファイル '{key_file_path}' が見つかりません")
        return None
    except Exception as e:
        print(f"Error: 鍵ファイルの読み込みに失敗しました - {str(e)}")
        return None

def main():
    """メイン関数"""
    parser = argparse.ArgumentParser(
        description='暗号化された設定ファイルを復号します',
        formatter_class=argparse.RawDescriptionHelpFormatter,
        epilog="""
使用例:
  # 暗号鍵を直接指定
  python decrypt.py encrypted_settings/a1b2c3d4...abc123.enc "暗号鍵文字列"
  
  # 暗号鍵ファイルから読み込み
  python decrypt.py encrypted_settings/a1b2c3d4...abc123.enc -k encrypted_keys/設定名.key
  
  # 結果をファイルに保存
  python decrypt.py encrypted_settings/a1b2c3d4...abc123.enc -k encrypted_keys/設定名.key -o output.txt
        """
    )
    
    parser.add_argument('encrypted_file', 
                       help='復号する暗号化ファイルのパス')
    
    group = parser.add_mutually_exclusive_group(required=True)
    group.add_argument('password', nargs='?',
                      help='暗号鍵（文字列）')
    group.add_argument('-k', '--key-file',
                      help='暗号鍵ファイルのパス')
    
    parser.add_argument('-o', '--output',
                       help='復号結果の出力先ファイル（指定しない場合は標準出力）')
    
    args = parser.parse_args()
    
    # 暗号鍵の取得
    if args.key_file:
        password = load_key_from_file(args.key_file)
        if password is None:
            sys.exit(1)
    else:
        password = args.password
    
    # ファイルの復号
    result = decrypt_file(args.encrypted_file, password)
    if result is None:
        sys.exit(1)
    
    # 結果の出力
    if args.output:
        try:
            with open(args.output, 'w', encoding='utf-8') as f:
                f.write(result)
            print(f"復号結果を '{args.output}' に保存しました")
        except Exception as e:
            print(f"Error: ファイルの保存に失敗しました - {str(e)}")
            sys.exit(1)
    else:
        print("復号結果:")
        print("-" * 50)
        print(result)

if __name__ == "__main__":
    main()
```

### 使用方法
1. 上記のスクリプトを`decrypt.py`として保存
2. 以下のコマンドで復号を実行

#### 方法1: 暗号鍵ファイルを使用（推奨）
```bash
python decrypt.py encrypted_settings/3f07390e65c420dd9c37ae30f91a11782462f66163a034677a3672799119de5a.enc -k encrypted_keys/アルスがラナーン城に触れた後にたどり着いた年@2025-F6CCA1B7-030C-0024-A414-1322368FFE3A.key
```

#### 方法2: 暗号鍵を直接指定
```bash
python decrypt.py encrypted_settings/3f07390e65c420dd9c37ae30f91a11782462f66163a034677a3672799119de5a.enc "bc9f2ba16573b0c131c6cacb528c1c0d8ab57ce8aac8741a9a2f8a329563a18573b3245d105e63fefbc18ae4dc248bde1e43ea95a2bddc265cd885baf03ec764abac444a3bf0e2028b8615a306a8960cfe"
```

#### 方法3: 結果をファイルに保存
```bash
python decrypt.py encrypted_settings/3f07390e65c420dd9c37ae30f91a11782462f66163a034677a3672799119de5a.enc -k encrypted_keys/アルスがラナーン城に触れた後にたどり着いた年@2025-F6CCA1B7-030C-0024-A414-1322368FFE3A.key -o 復号結果.txt
```

#### ヘルプの表示
```bash
python decrypt.py -h
```

### 暗号鍵の取得方法
`encrypted_keys`ディレクトリから対応する`.key`ファイルを開いて暗号鍵を取得します：

```bash
# 例：アルスがラナーン城に触れた後にたどり着いた年の暗号鍵を確認
cat "encrypted_keys/アルスがラナーン城に触れた後にたどり着いた年@2025-F6CCA1B7-030C-0024-A414-1322368FFE3A.key"
```

出力例：
```
bc9f2ba16573b0c131c6cacb528c1c0d8ab57ce8aac8741a9a2f8a329563a18573b3245d105e63fefbc18ae4dc248bde1e43ea95a2bddc265cd885baf03ec764abac444a3bf0e2028b8615a306a8960cfe
```

### オンラインツール使用者向け
技術的な詳細に不慣れな方は、以下の手順で確認可能です：

1. `published_settings`で公開される設定内容を確認
2. 内容が論理的に一貫しているか確認
3. 作品との整合性を確認

## 3. 完全な検証手順

### ステップ1: ファイル名検証
1. `revealed_settings/アルスがラナーン城に触れた後にたどり着いた年@2025-F6CCA1B7-030C-0024-A414-1322368FFE3A.txt`で設定の存在を確認
2. ファイル名「アルスがラナーン城に触れた後にたどり着いた年@2025-F6CCA1B7-030C-0024-A414-1322368FFE3A.txt」のSHA256を計算
3. `encrypted_settings`内の対応するハッシュファイルを特定

### ステップ2: 内容検証
1. `published_settings/アルスがラナーン城に触れた後にたどり着いた年@2025-F6CCA1B7-030C-0024-A414-1322368FFE3A.txt`で設定内容を確認
2. `encrypted_keys/アルスがラナーン城に触れた後にたどり着いた年@2025-F6CCA1B7-030C-0024-A414-1322368FFE3A.key`から暗号鍵を取得
3. 暗号鍵を使って対応する`.enc`ファイルを復号
4. 復号結果と`published_settings`の内容を比較

### ステップ3: 整合性確認
1. 復号した内容と公開設定が完全に一致することを確認
2. GitHubのコミット履歴で`.enc`ファイルの作成日時を確認

## 4. 検証例

### ファイル名検証の例
```
公開されたファイル名: "アルスがラナーン城に触れた後にたどり着いた年@2025-F6CCA1B7-030C-0024-A414-1322368FFE3A.txt"
SHA256計算結果: 3f07390e65c420dd9c37ae30f91a11782462f66163a034677a3672799119de5a
encrypted_settingsのファイル: 3f07390e65c420dd9c37ae30f91a11782462f66163a034677a3672799119de5a.enc
→ 一致！事前に存在していたことを確認
```

### 内容検証の例
```bash
# 1. 暗号鍵ファイルを使って復号
python decrypt.py encrypted_settings/3f07390e65c420dd9c37ae30f91a11782462f66163a034677a3672799119de5a.enc -k "encrypted_keys/アルスがラナーン城に触れた後にたどり着いた年@2025-F6CCA1B7-030C-0024-A414-1322368FFE3A.key"

# 2. 復号結果をファイルに保存
python decrypt.py encrypted_settings/3f07390e65c420dd9c37ae30f91a11782462f66163a034677a3672799119de5a.enc -k "encrypted_keys/アルスがラナーン城に触れた後にたどり着いた年@2025-F6CCA1B7-030C-0024-A414-1322368FFE3A.key" -o decrypted_content.txt

# 3. published_settingsの内容と比較
diff decrypted_content.txt "published_settings/アルスがラナーン城に触れた後にたどり着いた年@2025-F6CCA1B7-030C-0024-A414-1322368FFE3A.txt"
→ 一致すれば事前に考えられていた設定であることを確認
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