# Kaggle 公式 Titanic Tutorial 完全解説
## Alexis Cook による初心者向けガイド

---

## 概要

Kaggle の公式 Titanic Tutorial は、機械学習の初心者向けに設計された包括的なガイドです。データ分析から モデル構築、提出まで の全プロセスをステップバイステップで解説しています。

---

## 目次

1. コンペティションの理解
2. データの読み込みと探索
3. 特徴エンジニアリング
4. モデルの構築と評価
5. 結果の改善
6. 最終提出

---

## 1. コンペティションの理解

### 問題設定

Titanic コンペティションは **二項分類問題** です。

```
入力: 乗客の属性（年齢、性別、クラスなど）
出力: 生存/沈没（0 or 1）
```

### 評価指標

**Accuracy（正答率）**

```
正解数 / 全体数 = 生存予測が正しかった割合
```

例：418 人中 323 人の予測が正しい → 77.3% の精度

---

## 2. データの読み込みと探索

### 2-1. ライブラリのインポート

```python
import pandas as pd
import numpy as np
from sklearn.ensemble import RandomForestClassifier
from sklearn.metrics import mean_absolute_error

# データ読み込み
train_data = pd.read_csv('../input/titanic/train.csv')
test_data = pd.read_csv('../input/titanic/test.csv')
```

### 2-2. データの構造確認

```python
train_data.head()      # 最初の 5 行表示
train_data.info()      # データ型と欠損値確認
train_data.describe()  # 統計情報
```

### 2-3. 欠損値の確認

```python
train_data.isnull().sum()
```

**Titanic データの欠損値：**
- Age: 177 個（~20%）
- Cabin: 687 個（~77%）
- Embarked: 2 個

### 2-4. 基本統計量

```
PassengerId    891
Survived       891  # 目的変数
Pclass         891  # クラス
Name           891  # 名前
Sex            891  # 性別
Age            714  # 欠損あり
SibSp          891  # 兄弟姉妹・配偶者の数
Parch          891  # 親・子の数
Ticket         891  # チケット番号
Fare           891  # 運賃
Cabin          204  # 客室番号（欠損多）
Embarked       889  # 乗船港
```

---

## 3. 特徴エンジニアリング

### 3-1. 不要な列の削除

```python
# 予測に不要な列を削除
features_to_drop = ['Name', 'Ticket', 'Cabin', 'PassengerId']

X_train = train_data.drop(features_to_drop, axis=1)
y_train = train_data['Survived']

X_test = test_data.drop(features_to_drop, axis=1)
```

**理由：**
- Name: 個人の名前は予測に関係ない
- Ticket: チケット番号も予測に関係ない
- Cabin: 77% が欠損（使用困難）
- PassengerId: 単なる ID

### 3-2. カテゴリ変数の処理

```python
# 数値型の列を抽出
numerical_cols = [col for col in X_train.columns 
                  if X_train[col].dtype in ['int64', 'float64']]

# カテゴリ型の列を抽出
categorical_cols = [col for col in X_train.columns 
                    if X_train[col].dtype == 'object']

print("Numerical columns:", numerical_cols)
# ['Pclass', 'Age', 'SibSp', 'Parch', 'Fare']

print("Categorical columns:", categorical_cols)
# ['Sex', 'Embarked']
```

### 3-3. 欠損値の処理

#### 数値の欠損値：中央値で埋める

```python
from sklearn.impute import SimpleImputer

# Age の欠損値を中央値で埋める
imputer = SimpleImputer(strategy='median')

X_train[numerical_cols] = imputer.fit_transform(X_train[numerical_cols])
X_test[numerical_cols] = imputer.transform(X_test[numerical_cols])
```

#### カテゴリの欠損値：最頻値で埋める

```python
imputer_cat = SimpleImputer(strategy='most_frequent')

X_train[categorical_cols] = imputer_cat.fit_transform(X_train[categorical_cols])
X_test[categorical_cols] = imputer_cat.transform(X_test[categorical_cols])
```

### 3-4. カテゴリ変数のエンコーディング

```python
from sklearn.preprocessing import LabelEncoder

# カテゴリ変数を数値に変換
label_encoder = LabelEncoder()

X_train['Sex'] = label_encoder.fit_transform(X_train['Sex'])
X_test['Sex'] = label_encoder.transform(X_test['Sex'])

X_train['Embarked'] = label_encoder.fit_transform(X_train['Embarked'])
X_test['Embarked'] = label_encoder.transform(X_test['Embarked'])
```

**Sex のエンコーディング:**
- male → 1
- female → 0

**Embarked のエンコーディング:**
- C → 0
- Q → 1
- S → 2

---

## 4. モデルの構築と評価

### 4-1. Random Forest モデルの構築

```python
from sklearn.ensemble import RandomForestClassifier
from sklearn.model_selection import cross_val_score

# モデルを定義
model = RandomForestClassifier(
    n_estimators=100,
    max_depth=5,
    random_state=1
)

# 訓練データで訓練
model.fit(X_train, y_train)

# 予測
predictions = model.predict(X_test)
```

### 4-2. 交差検証で性能を評価

```python
# 5 分割交差検証
cv_scores = cross_val_score(model, X_train, y_train, 
                            cv=5, scoring='accuracy')

print("CV Scores:", cv_scores)
print("CV Mean:", cv_scores.mean())

# 出力例:
# CV Scores: [0.83707865 0.81564246 0.78089888 0.79104477 0.77617328]
# CV Mean: 0.8 (80% の精度)
```

### 4-3. テストセットで予測

```python
# テストセットの予測
test_predictions = model.predict(X_test)

print("Predictions:", test_predictions[:10])
# [0 1 0 0 1 0 0 1 1 0]
```

---

## 5. 結果の改善

### 5-1. 特徴量の重要度確認

```python
# どの特徴が最も重要か確認
feature_importance = pd.DataFrame({
    'Feature': X_train.columns,
    'Importance': model.feature_importances_
}).sort_values('Importance', ascending=False)

print(feature_importance)
```

**Titanic での重要度（典型例）:**

| 特徴 | 重要度 |
|------|--------|
| Sex | 0.30+ |
| Pclass | 0.20+ |
| Age | 0.15+ |
| Fare | 0.10+ |

### 5-2. ハイパーパラメータの調整

```python
# max_depth を試す
for max_depth in [1, 2, 3, 4, 5, 10]:
    model = RandomForestClassifier(
        n_estimators=100,
        max_depth=max_depth,
        random_state=1
    )
    
    cv_scores = cross_val_score(model, X_train, y_train, cv=5)
    print(f"max_depth={max_depth}, CV Mean: {cv_scores.mean():.4f}")
```

**出力例:**
```
max_depth=1, CV Mean: 0.7143
max_depth=2, CV Mean: 0.7500
max_depth=3, CV Mean: 0.8050
max_depth=4, CV Mean: 0.8157
max_depth=5, CV Mean: 0.8048 ← 最適
```

### 5-3. 複数モデルの比較

```python
from sklearn.ensemble import GradientBoostingClassifier
from sklearn.svm import SVC

models = {
    'Random Forest': RandomForestClassifier(n_estimators=100, random_state=1),
    'Gradient Boosting': GradientBoostingClassifier(random_state=1),
    'SVM': SVC(random_state=1)
}

for name, model in models.items():
    cv_scores = cross_val_score(model, X_train, y_train, cv=5)
    print(f"{name}: {cv_scores.mean():.4f}")
```

---

## 6. 最終提出

### 6-1. 提出ファイルの作成

```python
# 最終的なモデルで予測
model = RandomForestClassifier(
    n_estimators=100,
    max_depth=5,
    random_state=1
)
model.fit(X_train, y_train)

test_predictions = model.predict(X_test)

# 提出フォーマット
output = pd.DataFrame({
    'PassengerId': test_data.PassengerId,
    'Survived': test_predictions
})

output.to_csv('submission.csv', index=False)

print("Submission saved!")
print(output.head())
```

### 6-2. 提出フォーマットの確認

```
PassengerId,Survived
892,0
893,0
894,0
895,0
896,1
...
```

---

## 7. Titanic Tutorial のキーポイント

### 7-1. データ処理の重要性

```
データの質 > モデルの複雑さ
```

- 欠損値処理が正確であることが重要
- 不要な列を削除することで ノイズを減らす

### 7-2. 特徴エンジニアリング

初心者向けのアプローチ：

1. **不要な列を削除** → Name, Ticket, Cabin
2. **欠損値を処理** → 中央値 / 最頻値で埋める
3. **カテゴリ変数をエンコード** → 数値に変換

**高度なアプローチ（後から）：**
- Title 抽出
- FamilySize 作成
- Fare ビニング

### 7-3. モデル選択と評価

**シンプルから始める:**
1. Random Forest（基本）
2. Gradient Boosting（改善）
3. アンサンブル（さらに改善）

**評価方法:**
- 訓練スコア：モデルが訓練データにどれだけ適合したか
- CV スコア：汎化性能（重要）
- テストスコア：実際の性能

### 7-4. 過学習への対策

```python
# 過学習を防ぐ
model = RandomForestClassifier(
    n_estimators=100,
    max_depth=5,           # 深すぎない
    min_samples_split=5,   # リーフのサイズを制限
    random_state=1
)
```

---

## 8. Titanic Tutorial vs 実践的なアプローチ

### Tutorial のアプローチ

```
シンプル・理解しやすい
↓
Accuracy: ~0.65-0.70
```

**メリット:**
- 初心者が理解しやすい
- 基本の流れを学べる

**デメリット:**
- スコア改善の余地がある
- 特徴エンジニアリングが限定的

### 実践的なアプローチ（前述）

```
高度な特徴エンジニアリング + 最適化
↓
Accuracy: ~0.77-0.80
```

**メリット:**
- より高いスコア
- 実務的なスキル習得

**デメリット:**
- 複雑性が増す
- 試行錯誤が必要

---

## 9. Tutorial から学ぶべきこと

### 9-1. 問題解決の流れ

```
1. データ理解（EDA）
   ↓
2. データ前処理（欠損値・カテゴリ処理）
   ↓
3. モデル構築
   ↓
4. 評価（交差検証）
   ↓
5. 改善（特徴エンジニアリング・ハイパーパラメータ）
   ↓
6. 提出
```

### 9-2. 機械学習のベストプラクティス

- **訓練セットとテストセットを分ける**
- **交差検証で汎化性能を確認**
- **複数モデルを比較**
- **過学習に注意**
- **結果を可視化して理解**

### 9-3. コード品質

```python
# 良い例：変数名が明確、処理が一貫
numerical_cols = [col for col in X_train.columns 
                  if X_train[col].dtype in ['int64', 'float64']]

# 悪い例：何をしているか不明確
cols = [c for c in X if X[c].dtype in ['int64', 'float64']]
```

---

## 10. Tutorial から実践への応用

### 初心者向け Titanic（Tutorial）

1. 基本的な欠損値処理
2. カテゴリ変数の単純な変換
3. Random Forest で予測
4. スコア: 0.65-0.70

### 中級者向け Titanic（実践）

1. 高度な特徴エンジニアリング（Title 抽出など）
2. GridSearchCV でハイパーパラメータ最適化
3. 複数モデルの比較（RF、XGBoost、LightGBM）
4. スコア: 0.77-0.80

### 上級者向け Titanic

1. アンサンブル学習（Stacking）
2. Bayesian Optimization
3. カスタム特徴エンジニアリング
4. スコア: 0.80+

---

## まとめ

Kaggle 公式 Titanic Tutorial は、**機械学習の基本を学ぶ最適な教材** です。

**学べる内容：**
- データ分析の流れ
- データ前処理
- モデル構築と評価
- 結果の改善方法

**次のステップ：**
- Tutorial の内容を深掘り（特徴エンジニアリング）
- ハイパーパラメータ最適化
- 複数モデルの比較
- 他のコンペへの応用

Tutorial をステップアップポイントとして、さらに高度な技術を習得していくことが、Kaggle での成功への道です。

