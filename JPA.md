# JPA（Java Persistence API）とは
* RDBへのアクセスを行うためのフレームワーク
* 仕様の定義をしているだけで、実装は提供していない。JPAの実装はHibernateのようなO/R Mapperを開発しているベンダーによって、参照実装として提供されている
* データベースアクセスというより、「**データの永続化**」の機能を提供
  * 永続化
    プログラムが終了したあともデータが残っている状態。DBにデータを保存し、それを必要に応じて取り出すことでそれを可能にする
* JDBC（DBアクセス）との違いは、データのオブジェクトを保存するとそのまま保存されるということ（DBにアクセスして保存のためのクエリーを実行するということを意識しない）
* JPAの裏側ではDBアクセスをしているが、表側ではJavaのオブジェクトを保存したり取り出したりしているだけ
* JPAではDBアクセスにJPQLという簡易言語が用意されている。JPQLはSQLに似ているが、DBごとに異なる方言はなく、1つの記述形式で様々なDBに同じようにアクセス可能

# リンク
http://terasolunaorg.github.io/guideline/current/ja/ArchitectureInDetail/DataAccessDetail/DataAccessJpa.html
