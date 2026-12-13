# 注文台帳をどこまで戻せるか

**ミニ演習｜データベース・データシステム**　架空の注文台帳を使い、変更を取り消した後の状態、バックアップが含む最後の確定取引、復元先を受け入れる条件を順に判断する。扱うのは論理照合と時間判断だけである。Python標準の `sqlite3` とメモリーDBを検算器として使う。本番RDBの操作教材ではない。

## 1　変更を取り消す

台帳の1行は「注文ID、金額（円）」である。注文IDは空でない一意の文字列、金額は正の整数とする。同じIDに同じ金額が対応することまでが照合の条件である。以下はすべて同じ架空日のUTC。取引時刻は確定（COMMIT）の時刻で、バックアップの作成時刻とは区別する。

| 時刻 | 元の台帳で起きたこと |
|---|---|
| 09:50:00.000 | Aを1,200円で確定 |
| 09:54:59.999 | Bを2,300円で確定。この取引までを収録したバックアップ「早」を保管 |
| 09:55:00.000 | Cを3,500円で確定。この取引までを収録したバックアップ「境」を保管 |
| 09:58:00.000 | Dを4,000円で確定。以降の取引を収録したバックアップはない |
| 09:59:59.999 | 作業者が変更トランザクションを開始。Bを誤って2,400円に更新し、同じ接続で読み返す。未確定 |
| 10:00:00.000 | 障害を宣言。演習では未確定変更を明示的にROLLBACKし、これ以降、元の台帳には書き込まない |

**問1**　変更中に作業者が読んだBの金額、ROLLBACK直後のBの金額、直後の台帳の件数と総額を記入する。Dの扱いはBの変更とどう違うか。

記入欄　変更中のB［　　　　］円 → 切戻し後［　　　　］円 ／ ［　　］件・［　　　　］円。DとBの違い［　　　　　　　　　］。

## 2　復元点と期限を決める

各ケースは同じ障害から始まる独立した試行である。指定のバックアップを毎回新しい復元先にコピーする。照合の正解表は上の確定履歴から、そのバックアップの収録点までを取り出して作る。障害直前の元の台帳には、その収録点より新しい注文もある。

- **内容**　読んだ全行を注文ID順に並べ、正解表と（注文ID、金額）の組がすべて一致するか調べる。件数と総額は補助値である。
- **RPO**　目標は5分以内。障害宣言時刻から、指定バックアップで復元可能な最新の確定取引の時刻を引く。復元可能性はバックアップの全行と確定履歴の照合で先に確かめる。復元先だけに転記ミスがある場合も、元のバックアップの収録点は同じである。
- **RTO**　目標は障害宣言から15分以内。この演習の利用可能時刻は、隔離先が試験用の読取要求に応答可能になった時刻とする。管理用の照合処理はその前にも走れる。利用可能・照合完了の両方がそろう時刻（遅い方）で経過時間を測る。時間枠内に検査が終わっても、不一致が判明した復元先の復旧は未達と記録する。
- **境界と受入**　時刻はミリ秒精度。差を整数ミリ秒で計算し、分への切捨てや四捨五入はしない。ちょうど期限なら合格、1 msでも超えれば超過。内容一致・RPO内・RTO時間枠内の3条件がそろった隔離先だけを演習上「受入」とする。

| ケース | 使用バックアップ・隔離先での事象 | 利用可能 | 照合完了 |
|---|---|---|---|
| 甲 | 境をそのまま復元 | 10:12:00.000 | 10:15:00.000 |
| 乙 | 境を復元した後、隔離先だけでAとBの金額が入れ替わった | 10:10:00.000 | 10:11:00.000 |
| 丙 | 早をそのまま復元 | 10:12:00.000 | 10:13:00.000 |
| 丁 | 境をそのまま復元 | 10:15:00.001 | 10:14:59.999 |

**問2**　「早」「境」の正解表を注文IDと金額で書く。各ケースでバックアップに含まれない確定注文も挙げる。

記入欄　早［　　　　　　　　　］ ／ 境［　　　　　　　　　］。含まれない確定注文は甲［　　］乙［　　］丙［　　］丁［　　］。

**問3**　時間枠の判定は、内容の合否にかかわらず最後まで行う。乙ではどの行が違うか、丁ではどちらの時刻が判定を決めたかも書く。

| ケース | 読取件数・総額／内容判定 | 最新復元可能確定時刻／RPO差と判定 | 両方そろう時刻／RTO差と時間枠判定 | 受入可否・理由 |
|---|---|---|---|---|
| 甲 | | | | |
| 乙 | | | | |
| 丙 | | | | |
| 丁 | | | | |

**問4**　受入後に元DBへ切り戻すか、隔離先を昇格するか。問1で取り消した操作との違いを一文で書く。

記入欄［　　　　　　　　　　　　　　　　　　　　　　　　　　　　　　］

## 3　記入済み例

**問1**　Bは同じ接続で2,400円と読める。ROLLBACKすると2,300円に戻り、4件・11,000円になる。Dは変更開始前に確定しており残る。Bの2,400円に確定時刻はない。

**問2**　早は A＝1,200、B＝2,300。境はこれに C＝3,500 が加わる。甲・乙・丁のバックアップにはDがなく、丙にはCとDがない。たとえば甲ではDが欠けても、収録点の内容は一致しており、欠けうる時間幅も目標内である。

**問3**　差の単位はms。経過時間と内容を別の欄で判定する。

| ケース | 読取件数・総額／内容 | 最新復元可能確定時刻／RPO | 両方そろう時刻／RTO時間枠 | 受入可否・理由 |
|---|---|---|---|---|
| 甲 | 3件・7,000円／一致 | 09:55:00.000／300,000・内 | 10:15:00.000／900,000・内 | 可。両期限ちょうどで全行一致 |
| 乙 | 3件・7,000円／不一致 | 09:55:00.000／300,000・内 | 10:11:00.000／660,000・内 | 否。Aが2,300円、Bが1,200円。照合は完了したが復旧未達 |
| 丙 | 2件・3,500円／一致 | 09:54:59.999／300,001・超過 | 10:13:00.000／780,000・内 | 否。収録点がRPO限度より1 ms古い |
| 丁 | 3件・7,000円／一致 | 09:55:00.000／300,000・内 | 10:15:00.001／900,001・超過 | 否。照合後、利用可能になるまでに期限を1 ms超えた |

**問4**　問1では未確定の変更を同じトランザクション内で取り消した。甲で受け入れたのは隔離先の検算結果である。元の台帳には確定済みのDがあり、上書きすると失われる。どのケースでも本番接続の切替や運用再開条件を検証していないため、元DBへの切戻しも隔離先の昇格も行わない。

## 4　自己採点（10点）

| 配点 | 加点条件 |
|---|---|
| 問1　2点 | Bの前後と確定の区別で1点。Dが残る理由、件数、総額で1点 |
| 問2　2点 | 早・境の正解表で1点。各ケースの未収録確定注文で1点 |
| 問3　4点 | 各行1点。内容、RPOの基準時刻と差、RTOの採用時刻と差、受入理由がそろえば加点 |
| 問4　2点 | 未確定変更の取消しと元DBへの上書きの違いで1点。隔離先の受入範囲と昇格を行わない理由で1点 |

## 5　手元で検算する

次のコードをPython 3でそのまま実行する。DBはすべてメモリー内に置く。時刻は固定入力で、処理速度は測定しない。注文ID順の正解表、時間差、各判定が記入済み例と一致すると、最後に `OK` が出る。

```python
import sqlite3
from contextlib import ExitStack, closing


def memory_db(stack):
    db = sqlite3.connect(":memory:", isolation_level=None)
    return stack.enter_context(closing(db))


def rows(db):
    return db.execute("SELECT id, yen FROM orders ORDER BY id").fetchall()


def ms(clock):
    # 同じ日付内の HH:MM:SS.mmm を、午前0時からの整数msに直す。
    hour, minute, rest = clock.split(":")
    second, milli = rest.split(".")
    return ((int(hour) * 60 + int(minute)) * 60 + int(second)) * 1000 + int(milli)


# 架空の確定履歴。各取引で1件ずつ新規注文を確定した。
ledger = [
    ("09:50:00.000", "A", 1200),
    ("09:54:59.999", "B", 2300),
    ("09:55:00.000", "C", 3500),
    ("09:58:00.000", "D", 4000),
]
cuts = {"早": "09:54:59.999", "境": "09:55:00.000"}
incident = ms("10:00:00.000")
rpo_limit, rto_limit = 300_000, 900_000

# ケース、バックアップ、入替えの有無、利用可能時刻、照合完了時刻
cases = [
    ("甲", "境", False, "10:12:00.000", "10:15:00.000"),
    ("乙", "境", True,  "10:10:00.000", "10:11:00.000"),
    ("丙", "早", False, "10:12:00.000", "10:13:00.000"),
    ("丁", "境", False, "10:15:00.001", "10:14:59.999"),
]
# 記入済み例との突合用（件数、総額、差分ID、RPO差、RTO差、受入）
answers = {
    "甲": (3, 7000, [],         300000, 900000, True),
    "乙": (3, 7000, ["A", "B"], 300000, 660000, False),
    "丙": (2, 3500, [],         300001, 780000, False),
    "丁": (3, 7000, [],         300000, 900001, False),
}

with ExitStack() as stack:
    source = memory_db(stack)
    source.execute("""
        CREATE TABLE orders (
            id TEXT NOT NULL PRIMARY KEY CHECK (typeof(id) = 'text' AND id <> ''),
            yen INTEGER NOT NULL CHECK (typeof(yen) = 'integer' AND yen > 0)
        )
    """)
    backups = {}
    for committed, order_id, yen in ledger:
        source.execute("BEGIN")
        source.execute("INSERT INTO orders VALUES (?, ?)", (order_id, yen))
        source.execute("COMMIT")
        for name, cut in cuts.items():
            if committed == cut:
                backups[name] = memory_db(stack)
                source.backup(backups[name])

    before = rows(source)
    source.execute("BEGIN")
    source.execute("UPDATE orders SET yen = 2400 WHERE id = 'B'")
    assert source.in_transaction and dict(rows(source))["B"] == 2400
    source.execute("ROLLBACK")
    assert rows(source) == before == [("A", 1200), ("B", 2300), ("C", 3500), ("D", 4000)]
    print("変更中 B=2400 → ROLLBACK後 B=2300、4件・11000円")

    for case, name, swap, available, checked in cases:
        history = [entry for entry in ledger if ms(entry[0]) <= ms(cuts[name])]
        expected = sorted((order_id, yen) for _, order_id, yen in history)
        assert rows(backups[name]) == expected
        latest_commit = history[-1][0]
        target = memory_db(stack)
        backups[name].backup(target)
        if swap:
            target.execute("""
                UPDATE orders SET yen = CASE id WHEN 'A' THEN 2300 WHEN 'B' THEN 1200 END
                WHERE id IN ('A', 'B')
            """)

        actual = rows(target)
        matches = actual == expected
        wanted, got = dict(expected), dict(actual)
        changed = sorted(k for k in wanted.keys() | got.keys() if wanted.get(k) != got.get(k))
        rpo = incident - ms(latest_commit)
        end = max(available, checked, key=ms)
        rto = ms(end) - incident
        rpo_ok = rpo <= rpo_limit
        time_ok = rto <= rto_limit
        accept = matches and rpo_ok and time_ok
        total = sum(yen for _, yen in actual)
        assert (len(actual), total, changed, rpo, rto, accept) == answers[case]
        assert rows(source) == before and rows(backups[name]) == expected
        print(f"{case} {len(actual)}件・{total}円 差分ID={','.join(changed) or 'なし'} "
              f"確定={latest_commit} RPO={rpo}ms({'内' if rpo_ok else '超過'}) "
              f"完了={end} RTO時間枠={rto}ms({'内' if time_ok else '超過'}) "
              f"受入={'可' if accept else '否'}")
print("OK")
```

## 6　既存章とのつながり

- RPOとRTOの定義は、[『クラウドインフラ設計・構築ガイド』第8章](https://github.com/itdojp/cloud-infra-book/blob/d27902e77d349ece0332c5f290037940da0d9c9a/docs/chapter-chapter08/index.md#L11-L31)を参照。この演習では、各バックアップを確定取引の直後に取ったと仮定している。実際には、無更新の時間があっても、最後の取引時刻だけでなく、どの時点まで整合した状態に戻せるかを証拠から確かめる。
- 実際の変更作業は、[『Supabaseアーキテクチャ』第8章の検証環境・マイグレーション](https://github.com/itdojp/supabase-architecture-patterns-book/blob/c5c73733db7a0b08176114491c22f3f4f9ca9d8f/docs/chapters/chapter08/index.md#L1672-L1696)と分けて扱う。この演習は合成の4ケースを検算するだけで、PostgreSQL、実環境の復旧時間、読者の学習効果は検証していない。
