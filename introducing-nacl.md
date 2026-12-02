# NaClのご紹介

author
:   前田 修吾

institution
:   株式会社ネットワーク応用通信研究所

allotted_time
:   10m

# 会社概要

* 名称: (株)ネットワーク応用通信研究所(NaCl)
* 設立: 2001年7月17日(1997年創業)
* 拠点: 松江本社・東京支社
* 業務内容: ソフトウェアの受託開発

# Purpose

* プログラミングでよろこびを

# 創業の経緯

* linux.or.jpのサーバ管理のため設立
* 創業年にRubyの作者まつもとさんが入社

# 得意とする分野

* OSSを活用したシステム開発
  * ミドルウェアまわりの問題解決
* Webアプリケーション開発
  * Ruby/Rails

# OSSに関わる主なメンバー

![](members.png){:relative_width='100'}

# Rubyアソシエーション

* 一般財団法人Rubyアソシエーション
* Rubyの普及・発展のために設立
* まつもとさんが理事長、前田が事務局長
* NaClはPlatinumスポンサーとして協賛

# RubyGems.org Supporters

* RubyGems.orgの運営及び開発支援金
* RubyGems.orgはRuby Centralが運営・開発
* Rubyアソシエーション経由で協賛

# イベント協賛

| RubyKaigi 2026 | 関西Ruby会議09 |
| 関ケ原Ruby会議01 | PicoRubyKaigi 2026 |
| 松江Ruby会議12 | RubyWorld 2026 |
| Redmine Japan vol5 | 中高生Rubyプログラミングコンテスト |

# Kaigi on Rails 2026

* まつもとさんの基調講演『I Want Both』
  * 開発効率 & 実行効率
  * CRuby(インタプリタ/JIT) & Spinel(AOTコンパイラ)

# KaigiEffect

* プログラミング言語Quarz
  * https://quarz.dev

![](qr_social_nacl.png){:relative_height='80'}

# 名前の由来

* Quartz(石英) → Quarz
* 相転移
  * α石英とβ石英
  * インタプリタとコンパイラ

# Quarzの特徴

* インタプリタ & コンパイラ
* Ruby風の静的型付言語(Crystal/Shiika)
* 不変データ
* 軽量タスク

# インタプリタ & コンパイラ

* `quarz run`でインタプリタ実行
* `quarz build`でAOTコンパイル

# 静的型付言語

```ruby
class Account
  @id: Int                  # immutable field
  var @balance: Int = 0     # mutable field
  attr_reader :id, :balance

  def deposit(amount: Int)
    raise ArgumentError, "amount must be positive" unless amount > 0
    @balance += amount
  end
end
```

# 不変データ

* Array, Hash, Stringなどがimmutable

```ruby
xs = [1, 2, 3]
xs.push!(4)      # a shorthand for xs = xs.push(4)
ys = xs.push(5)  # a new array; xs is unchanged
```

* 参照が一意なら破壊的に更新

# 軽量タスク

```ruby
results = Task.scope { |scope|
  tasks = (1..4).map { |n| scope.spawn { ... } }
  tasks.map(&:await)
}
```

* タスク間では不変データのみ共有
  * ChannelやAtomでやり取り

# コンパイル時のメタプログラミング

```ruby
abstract class Model
  static def self.has_many[T <: Model](target: Type[T])
    fk = target.field("#{name.downcase}_id".to_sym) ||
         raise "#{target.name} has no foreign key to #{name}"
    table = "#{target.name.downcase}s"
    def_method("#{table}_sql".to_sym) do -> String
      "SELECT * FROM #{table} WHERE #{fk.name} = #{id}"
    end
  end
end
```

# Rubyでボツになったアイデアの採用

* `:=`によるローカル変数の宣言
* Scala風のfor comprehension
* `&&`や`||`の再定義
* `obj.:foo` (メソッドオジェクト)

# Cog(歯車)

* パッケージ(Rubyでいうgem)
* bezel: Webアプリケーションフレームワーク
* rotor: Functional-Relational Mapper
* divider: ジョブキュー

# 本番運用

* Fediverseアカウント
  * https://social.netlab.jp/@info

![](qr_social_nacl.png){:relative_height='80'}

# AIで全部作ればいいという論調

* AIを使っても大変なのでおすすめはしない
* Rubyのエコシステムはよくできている

# スモウルビープログラミング甲子園

![](koshien.png){:relative_width='100'}
