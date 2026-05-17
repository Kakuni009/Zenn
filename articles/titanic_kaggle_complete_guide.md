# Kaggle Titanic コンペ実践ガイド
## 初心者から最適化までの全プロセス

---

## 目次

1. 環境構築
2. データ取得と探索
3. 基本モデル構築
4. 特徴エンジニアリング
5. モデル最適化
6. 最終結果と学習

---

## 1. 環境構築

### 1-1. Kaggle CLI 設定

```powershell
conda activate kaggle
$env:KAGGLE_API_TOKEN = "KGAT_xxxxx"
```

### 1-2. データダウンロード

```powershell
cd C:\cloud\AI\claude_code\kaggle-workspace
kaggle competitions download -c titanic -p ./data/titanic
```

ダウンロードされるファイル：
- `train.csv`: 891 行 × 12 列（生存データ付き）
- `test.csv`: 418 行 × 11 列（生存データなし）
- `gender_submission.csv`: サンプル提出形式

### 1-3. Jupyter Lab 起動

```powershell
jupyter lab --ip=0.0.0.0 --port=8888 --no-browser
```

---

## 2. データ取得と探索（EDA）

### 2-1. データ読み込み

```python
import pandas as pd
import numpy as np
import matplotlib.pyplot as plt
import seaborn as sns

train = pd.read_csv('./data/titanic/train.csv')
test = pd.read_csv('./data/titanic/test.csv')

print("Train shape:", train.shape)  # (891, 12)
print("Test shape:", test.shape)    # (418, 11)
```

### 2-2. 欠損値確認

```python
print(train.isnull().sum())
```

結果：
- **Age**: 177 個（約 20%）
- **Cabin**: 687 個（約 77%）
- **Embarked**: 2 個（ほぼなし）

### 2-3. 生存率確認

```python
print(train['Survived'].value_counts(normalize=True))
```

結果：
- 沈没した: 61.6%
- 生き残った: 38.4%
→ **不均衡データ**

### 2-4. 主要特徴の可視化

#### 性別別生存率

```python
sns.barplot(data=train, x='Sex', y='Survived')
plt.title('Survival Rate by Sex')
```

**結果:**
- 女性: 74% 生存率
- 男性: 19% 生存率
→ **性別が最強の予測特徴**

#### クラス別生存率

```python
sns.barplot(data=train, x='Pclass', y='Survived')
plt.title('Survival Rate by Class')
```

**結果:**
- 1 等: 63% 生存率
- 2 等: 47% 生存率
- 3 等: 24% 生存率
→ **社会階級が影響**

#### SibSp（兄弟姉妹・配偶者）別

```python
print(train.groupby('SibSp')['Survived'].agg(['count', 'mean']))
```

**結果:**
- SibSp=0: 34.5% 生存率
- SibSp=1: 53.6% 生存率（最高）
- SibSp≥3: 急落（16.7% → 0%）
→ **小家族が有利**

#### Parch（親・子）別

```python
print(train.groupby('Parch')['Survived'].agg(['count', 'mean']))
```

**結果:**
- Parch=0: 34.4%
- Parch=1-2: 50-60%（最高）
- Parch≥4: 0-20%
→ **少人数の家族構成が有利**

---

## 3. 基本モデル構築

### 3-1. V1: 基本的な Random Forest

```python
from sklearn.ensemble import RandomForestClassifier
from sklearn.preprocessing import LabelEncoder

# データ準備
X = train[['Pclass', 'Sex', 'Age']].copy()
y = train['Survived']

# 欠損値を埋める
X['Age'] = X['Age'].fillna(X['Age'].median())

# Sex をエンコード
le = LabelEncoder()
X['Sex'] = le.fit_transform(X['Sex'])

# モデル構築
model = RandomForestClassifier(n_estimators=100, random_state=42)
model.fit(X, y)

print("Model Score:", model.score(X, y))  # 87.77%
```

**結果:** 訓練スコア 87.77%

### 3-2. テストデータで予測・提出

```python
X_test = test[['Pclass', 'Sex', 'Age']].copy()
X_test['Age'] = X_test['Age'].fillna(X['Age'].median())
X_test['Sex'] = le.transform(X_test['Sex'])

predictions = model.predict(X_test)

submission_v1 = pd.DataFrame({
    'PassengerId': test['PassengerId'],
    'Survived': predictions
})

submission_v1.to_csv('./submission.csv', index=False)
```

**Kaggle スコア: 0.64354**

---

## 4. 特徴エンジニアリング

### 4-1. V2: Title（敬称）と Fare を追加

```python
# データをコピー
df_train = train.copy()
df_test = test.copy()

# Title を抽出
df_train['Title'] = df_train['Name'].str.extract(' ([A-Za-z]+)\.', expand=False)
df_test['Title'] = df_test['Name'].str.extract(' ([A-Za-z]+)\.', expand=False)

# Title をマッピング
title_mapping = {
    'Mr': 1, 'Miss': 2, 'Mrs': 3, 'Master': 4,
    'Dr': 5, 'Rev': 5, 'Major': 5, 'Mlle': 2,
    'Col': 5, 'Don': 5, 'Mme': 3, 'Ms': 2,
    'Lady': 3, 'Sir': 5, 'Capt': 5, 'Countess': 3,
    'Jonkheer': 5
}

df_train['Title'] = df_train['Title'].map(title_mapping)
df_test['Title'] = df_test['Title'].map(title_mapping)

# FamilySize を作成
df_train['FamilySize'] = df_train['SibSp'] + df_train['Parch'] + 1
df_test['FamilySize'] = df_test['SibSp'] + df_test['Parch'] + 1

# IsAlone を作成
df_train['IsAlone'] = (df_train['FamilySize'] == 1).astype(int)
df_test['IsAlone'] = (df_test['FamilySize'] == 1).astype(int)

# モデル構築
features_v2 = ['Pclass', 'Sex', 'Age', 'FamilySize', 'IsAlone', 'Title', 'Fare']
X_train = df_train[features_v2].copy()
y_train = df_train['Survived']

X_train['Age'] = X_train['Age'].fillna(X_train['Age'].median())
X_train['Sex'] = le.fit_transform(X_train['Sex'])

model_v2 = RandomForestClassifier(n_estimators=100, random_state=42)
model_v2.fit(X_train, y_train)
```

**訓練スコア: 90.57%**
**Kaggle スコア: 0.76315** (+11.96%)

### 4-2. V3: Deck と Embarked を追加

```python
# Cabin から Deck を抽出
df_train['Deck'] = df_train['Cabin'].str[0]
df_test['Deck'] = df_test['Cabin'].str[0]

df_train['Deck'] = df_train['Deck'].fillna('U')
df_test['Deck'] = df_test['Deck'].fillna('U')

# Deck をマッピング
deck_mapping = {'U': 0, 'A': 1, 'B': 2, 'C': 3, 'D': 4, 'E': 5, 'F': 6, 'G': 7, 'T': 8}
df_train['Deck'] = df_train['Deck'].map(deck_mapping)
df_test['Deck'] = df_test['Deck'].map(deck_mapping)

# Embarked をマッピング
df_train['Embarked'] = df_train['Embarked'].fillna('S')
df_test['Embarked'] = df_test['Embarked'].fillna('S')

embarked_mapping = {'S': 1, 'C': 2, 'Q': 3}
df_train['Embarked'] = df_train['Embarked'].map(embarked_mapping)
df_test['Embarked'] = df_test['Embarked'].map(embarked_mapping)

features_v3 = ['Pclass', 'Sex', 'Age', 'FamilySize', 'IsAlone', 'Title', 
               'Fare', 'Deck', 'Embarked']
```

**訓練スコア: 94.73%**
**CV スコア: 83.61%**
**Kaggle スコア: 0.76315**（改善なし）

**学習:** Deck と Embarked は予測力が低い

### 4-3. V4: SibSp と Parch をカテゴリ化

```python
def categorize_sibsp(x):
    if x == 0:
        return 0
    elif x <= 2:
        return 1
    else:
        return 2

def categorize_parch(x):
    if x == 0:
        return 0
    elif x <= 2:
        return 1
    else:
        return 2

df_train['SibSp_cat'] = df_train['SibSp'].apply(categorize_sibsp)
df_test['SibSp_cat'] = df_test['SibSp'].apply(categorize_sibsp)

df_train['Parch_cat'] = df_train['Parch'].apply(categorize_parch)
df_test['Parch_cat'] = df_test['Parch'].apply(categorize_parch)

features_v4 = ['Pclass', 'Sex', 'Age', 'FamilySize', 'IsAlone', 'Title', 
               'Fare', 'Deck', 'Embarked', 'SibSp_cat', 'Parch_cat']
```

---

## 5. モデル最適化

### 5-1. GridSearchCV（Random Forest）

```python
from sklearn.model_selection import GridSearchCV

X_train = df_train[features_v4].copy()
y_train = df_train['Survived']

X_train['Age'] = X_train['Age'].fillna(X_train['Age'].median())
X_train['Fare'] = X_train['Fare'].fillna(X_train['Fare'].median())
X_train['Sex'] = le.fit_transform(X_train['Sex'])

param_grid = {
    'n_estimators': [100, 200, 300],
    'max_depth': [8, 10, 12, 15],
    'min_samples_split': [3, 5, 7],
    'min_samples_leaf': [1, 2]
}

grid_search = GridSearchCV(
    RandomForestClassifier(random_state=42, n_jobs=-1),
    param_grid,
    cv=5,
    scoring='accuracy',
    n_jobs=-1
)

grid_search.fit(X_train, y_train)

# 結果
# Best params: {'max_depth': 10, 'min_samples_leaf': 2, 'min_samples_split': 5, 'n_estimators': 100}
# Best CV Score: 0.8372606867114432
```

**Kaggle スコア: 0.77511** (+1.20%)

### 5-2. XGBoost（GridSearchCV）

```python
from xgboost import XGBClassifier

param_grid_xgb = {
    'max_depth': [4, 5, 6, 7],
    'learning_rate': [0.05, 0.1, 0.15],
    'n_estimators': [100, 200, 300],
    'subsample': [0.7, 0.8, 0.9]
}

grid_xgb = GridSearchCV(
    XGBClassifier(random_state=42, verbosity=0),
    param_grid_xgb,
    cv=5,
    scoring='accuracy',
    n_jobs=-1,
    verbose=1
)

grid_xgb.fit(X_train, y_train)

# 結果
# Best params: {'learning_rate': 0.05, 'max_depth': 5, 'n_estimators': 100, 'subsample': 0.7}
# Best CV Score: 0.8417550687339149
```

**Kaggle スコア: 0.76794**（Random Forest に負ける）

---

## 6. 最終結果と学習

### 6-1. スコア推移

| 提出 | モデル | 特徴数 | CV スコア | Kaggle スコア | 改善 |
|------|--------|--------|----------|-------------|------|
| v1 | Random Forest | 3 | - | 0.64354 | - |
| v2 | Random Forest | 7 | - | 0.76315 | +11.96% |
| v3 | Random Forest | 9 | 83.61% | 0.76315 | - |
| Final | RF + GridSearchCV | 11 | 83.73% | 0.77511 | +1.20% |
| XGBoost | XGBoost + GridSearchCV | 11 | 84.18% | 0.76794 | -0.72% |

**最高スコア: 0.77511（Random Forest GridSearchCV 最適化版）**

### 6-2. 特徴量の重要度（最終モデル）

| 特徴 | 重要度 |
|------|--------|
| Fare（運賃） | 21.61% |
| Sex（性別） | 19.64% |
| Title（敬称） | 22.48% |
| Age（年齢） | 12.83% |
| Pclass（クラス） | 7.99% |

→ **Title と Sex が支配的（42.12%）**

### 6-3. 重要な学習

#### 1. 特徴エンジニアリングが最重要

```
v1（基本） → v2（特徴追加）: +11.96% 改善
ハイパーパラメータ調整: +1.20% 改善
```

**特徴エンジニアリング >> ハイパーパラメータ最適化**

#### 2. CV スコアが高い ≠ テストスコアが高い

```
XGBoost: CV 84.18% > RF 83.73%
でも Kaggle: RF 0.77511 > XGBoost 0.76794
```

→ テストセットの分布が CV と異なる可能性

#### 3. 特徴の選択が重要

- Deck（77% 欠損）と Embarked は予測力が低い
- SibSp_cat と Parch_cat も重要度 < 3%

#### 4. モデル選択の実験は必要

- Random Forest が XGBoost より良い結果
- 問題によって最適なモデルは異なる

### 6-4. 実装上のベストプラクティス

#### 欠損値処理

```python
X['Age'] = X['Age'].fillna(X['Age'].median())  # 数値: 中央値
X['Embarked'] = X['Embarked'].fillna('S')       # カテゴリ: 最頻値
X['Cabin'] = X['Cabin'].fillna('U')             # Deck に変換
```

#### データ処理の順序

1. **探索的データ分析（EDA）** → パターン認識
2. **特徴エンジニアリング** → ビジネスロジック反映
3. **ハイパーパラメータ最適化** → モデル調整
4. **複数モデル比較** → 最適なモデル選択

#### 交差検証の重要性

```python
from sklearn.model_selection import cross_val_score

cv_scores = cross_val_score(model, X_train, y_train, cv=5)
print("CV Mean:", cv_scores.mean())  # 汎化性能の推定
```

---

## 7. 次のステップ

### より高いスコアを目指すために

1. **アンサンブル学習** → 複数モデルの投票
2. **ハイパーパラメータ微調整** → Bayesian Optimization
3. **追加の特徴エンジニアリング** → 相互作用項、多項式特徴
4. **データの不均衡対処** → SMOTE、クラス重み調整
5. **外部データの活用** → Titanic の歴史的情報

### 他のコンペへの応用

このプロセスはすべての Kaggle コンペに適用可能：

1. EDA で重要特徴を特定
2. 特徴エンジニアリングで予測力を最大化
3. GridSearchCV でハイパーパラメータ最適化
4. 複数モデルを比較して選択
5. Leaderboard でスコア改善を確認

---

## まとめ

**Titanic コンペを通じて学んだこと：**

- 特徴エンジニアリングは機械学習の最重要スキル
- CV スコアが高い ≠ テストスコアが高い
- モデル選択と ハイパーパラメータ調整の両方が必要
- 実験と反復が最適解への道
- 0.64 → 0.77（+20%）の改善は、地道な特徴エンジニアリングと最適化の積み重ね

**最高スコア: 0.77511**

