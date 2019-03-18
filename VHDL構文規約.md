# 基本構文

ここではVHDLソースファイルを構成する要素について説明する. 一般的な記述は参考文献に譲り, 個人的な規約について説明する. エンティティを記述するVHDLソースファイルは以下の要素で構成される.

- ソースヘッダ
- ライブラリ宣言
- エンティティ
- アーキテクチャ
    - 信号宣言
    - 信号割り当て

以下でそれぞれについて詳しくみていく.

## ソースヘッダ

ソースファイルの最上部にソースヘッダを記載する[[1](mark_vhdl)]\(p.44). 主にエンティティの情報について記述する. ソースヘッダは具体的に以下のように記述する. VHDLはコメントに2バイト文字が含まれるとコンパイラが認識してくれないことがあるので, コメントはすべて英語で書く.

```VHDL
-- =====================================================================
--  Title       : State machine
--
--  File Name   : STMCN.vhd
--  Project     : Sample
--  Block       : 
--  Tree        : 
--  Designer    : Suzuki,T. - HDK co.
--  Created     : 2019/03/13
--  Copyright   : 2019 HDK co.
--  License     : MIT License.
--                http://opensource.org/licenses/mit-license.php
-- =====================================================================
--  Rev.    Date        Designer    Change Description
-- ---------------------------------------------------------------------
--  v0.1    19/03/13    Suzuki,T.   First
-- =====================================================================
```

**タイトル**  
そのエンティティの簡単な説明.

**ファイル名**  
ファイル名. エンティティ名と一致させる.

**プロジェクト名**  
そのエンティティが含まれるプロジェクト名. 

**ブロック名**  
そのエンティティが含まれるブロック名. ブロックはプロジェクトを構成する大まかな単位.

**ツリー名**  
そのエンティティが含まれるツリー名. ツリーはブロックを構成する単位. あまり使わないので未記載のことが多い.

**デザイナー名**  
作った人. FPGAは回路なので**デザイナー**（たぶん）.

**製作日**  
作った日. バージョン履歴とかぶるけど.

**コピーライト**  
コピーライト. 公開する場合のみ記載.

**ライセンス**  
ライセンス. 公開する場合のみ記載.

**バージョン履歴**  
バージョン履歴. 変更があったら追記する. 

```VHDL
-- =====================================================================
--  Rev.    Date        Designer    Change Description
-- ---------------------------------------------------------------------
--  v0.1    19/03/13    Suzuki,T.   First
--  v0.2    19/03/14    Suzuki,T.   [add]add signal
-- =====================================================================
```

Descriptionにはタグ付けをする. タグの種類は以下の通り.

- add:仕様変更に伴う追加
- change:仕様変更に伴う変更
- fix:ソース上のバグの修正
- del:仕様変更に伴う削除
- clean:ソースの整理、コメントの削除（内容変更なし）

他にもrevert（変更取り消し）とか使ってるかもしれない. あんまり多いとタグの意味がないので明確にわかるように付けること. Descriptionが長くなるような改版はもっと細かく改版すべき.


## ライブラリ宣言

ソースヘッダの次にライブラリ宣言を記載する. テンプレ的に

```VHDL
library ieee;
use ieee.std_logic_1164.all;
use ieee.std_logic_unsigned.all;
```

と必ず記載する[[2](starc_rtl)]\(2.1.1). `IEEE`の他のライブラリを使うことはまずない. ユーザー定義のパッケージもここで宣言する.


## エンティティ

外部に接続する信号を記述する部分をエンティティという[[1](mark_vhdl)]\(p.42-48), [[3](hase_hard)]\(p.14-17).

```VHDL
entity STMCN is
    port(
    -- System --
        CLK         : in    std_logic;                      --(p) System clock
        nRST        : in    std_logic;                      --(n) System reset

    -- Control --
        INIT_STR    : in    std_logic;                      --(p) Initialization start pulse
        ST_STR      : in    std_logic;                      --(p) State machine start pulse
        PLS         : in    std_logic;                      --(p) State machine control pulse

    -- Output --
        MODE        : out   std_logic_vector(2 downto 0)    --(p) Out state
        );
end STMCN;
```

順序は主に`CLK`, `nRST`, 上位からのコントロール信号, ...の順番が多い[[2](starc_rtl)]\(3.1.3). エンティティで宣言する外部信号は区別のためすべて大文字（アッパースネークケース）で記載する. ただし負論理の信号は先頭に小文字の`n`を付ける. 各信号はコメントで信号の論理と説明を加える. `(p)`が正論理で`(n)`が負論理.

ポートの方向は`in`, `out`, `inout`のみを使用する[[2](starc_rtl)]\(2.1.3).

`generic`文を含んだエンティティを回路図エディタで使用すると, 数値の設定がソースファイル上と回路図エディタ上とで必要になるため`generic`文で定義しないことが望ましい. 再利用性を意識する場合はpackageとして分けて定数で宣言するべきである.

## アーキテクチャ

内部の回路を記述する部分をアーキテクチャという. アーキテクチャは内部で使用する信号の宣言を行う部分と内部の信号の動作を記述する部分の二つに分かれる.

### 信号宣言

信号宣言は具体的に以下のように記述する.

```VHDL
-- Parameter --
constant CntNum     : integer := 9;                         -- State machine count

-- Internal signals --
signal mode_i       : std_logic_vector(MODE'range);         --(p) Out state
signal cnt_i        : integer range 0 to CntNum;            --(p) State machine count

-- State machine --
type main_state is (
    WakeUp,     -- Device wake up
    Init,       -- Initialization
    Idle,       -- Idle
    StateA,     -- State A
    StateB,     -- State B
    TurnAround  -- Turn around idle
);
signal main_st      : main_state;
```

宣言する順番は

1. 定数
1. 内部信号
1. 配列
1. ステートマシン
1. コンポーネント
1. `function`文

である.

定数は単語の先頭を大文字（アッパーキャメルケース）にして記述する. `std_logic_vector`型の定数はビット幅を指定する必要はないが, その場合は`std_logic_vector(0 to n)`で定義される. integer型に関しては`range`を指定する必要はない.

内部信号はすべて小文字（スネークケース）で記述する. 明確に内部信号だとわかるように末尾に`_i`を付けることが多い. 内部信号は後述の信号割り当てで使用する順番に宣言していく. `integer`型は内部信号のみで使用し, 外部信号とは接続しない・外部信号と比較しないこと[[2](starc_rtl)]\(2.1.2). 外部信号に依存するような信号はアトリビュートで宣言する[[2](starc_rtl)]\(2.1.9).

配列は先頭に`ary_`をつけてスネークケースで記述する. 配列では同時に`type`定義を行う. このとき`type`名はアッパーキャメルケースで記述し, 末尾に`Typ`とつける.

```VHDL
-- Data array --
type AryRamTyp      is array (0 to 2**AW-1) of std_logic_vector(WDAT'range);
signal ary_ram      : AryRamTyp;                            --(p) RAM data array
```

ステートマシンは列挙タイプの`type`定義を行うが, ステートマシンの遷移順に宣言する. `type`名はスネークケースで末尾に`_state`を付ける（なぜか配列の場合と一貫していない）. ステートマシンの信号自体はスネークケースで末尾に`_st`を付ける.

コンポーネント宣言はライブラリ宣言のときに`use work.all`とすれば宣言しなくてよいが, なぜか定着していない.

`function`文自体あまり使われないが, エンティティの中で`function`の記述を行うのは好ましくない. パッケージに分けるべきである.

### 信号割り当て

アーキテクチャ宣言の`begin`以下では内部の回路を記述する. 順序回路の内部以外ではすべて並列に動作するが, 基本的には入力信号→出力信号となるように記述していくのが望ましい.

# 回路記述

以下ではアーキテクチャ内で記述する回路の例文を挙げる.

## 組み合わせ回路

組み合わせ回路の記述に特に規定はないが, 段数が増えると当然遅延が発生するため, 組み合わせ回路を複数段使うことは好ましくない.

## 順序回路

順序回路は非同期リセットとシステムCLKに同期した回路で記述する. 以下の記述が基本となる. この二つの信号以外をセンシティビティリストに加えることはまずない.

```VHDL
process (CLK, nRST) begin
    if (nRST = '0') then
        out_q_i <= '0';
    elsif (CLK'event and CLK = '1') then
        if (IN_S = '1') then
            out_q_i <= IN_D;
        else
            out_q_i <= out_q_i;
        end if;
    end if;
end process;
```

ただし, メモリの記述では非同期リセットが入らない.

```VHDL
process (CLK) begin
    if (CLK'event and CLK = '1') then
        if (WR = '1') then
            ary_ram(ADDR) <= WDAT;
        end if;
    end if;
end process;
```

また入出力に使う信号は順序回路の中で制御せず, 必ず内部信号で制御してから組み合わせ回路で外部に接続する.
```VHDL
OUT_Q <= out_q_i;
```

### カウンタ

カウンタの記述も同様に非同期リセットとシステムCLKで動作させる. カウントアップがその他の信号の場合でもCLKに同期させるため, センシティビティリストには含めない.

**`std_logic_vector`による記述**

```VHDL
process (CLK, nRST) begin
    if (nRST = '0') then
        cnt_vec <= (others => '0');
    elsif (CLK'event and CLK = '1') then
        if (cnt_vec = X"F") then
            cnt_vec <= (others => '0');
        else
            cnt_vec <= cnt_vec + 1;
        end if;
    end if;
end process;
```

**`integer`による記述**

```VHDL
process (CLK, nRST) begin
    if (nRST = '0') then
        cnt_int <= 0;
    elsif (CLK'event and CLK = '1') then
        if (cnt_int = 15) then
            cnt_i <= 0;
        else
            cnt_int <= cnt_int + 1;
        end if;
    end if;
end process;
```

カウンタの最大値が数値で直接指定されているがこれは望ましくなく, 
```VHDL
if (cnt_vec = CntMax) then
```
のように定数としておくべきである.

`std_logic_vector`の加算が`std_logic`型の`'1'`ではなく`integer`型の`1`となっているが, これは`std_logic_unsigned`のパッケージでオーバーロードされているためである[[3](hase_hard)]\(p.99-100). このため算術演算子と比較演算子は`integer`型でも問題ない（詳しくは[[3](hase_hard)]\(p.198-199)を見よ）.

## コンポーネント接続

ポートの接続ではコンポーネントの信号名は宣言する必要はないが, 可読性を考慮して以下のように記述するべきである[[2](starc_rtl)]\(3.2.3). コンポーネントにはラベルが必要で, ラベル名は先頭に`U_`を付けてアッパースネークケースで書く. 基本的にはエンティティの名前をそのまま使う.

```VHDL
ARY_AND_2IN : for i in IN_A'range generate
    U_AND_2IN : AND_2IN
    port map(
        IN_A    => IN_A(i),
        IN_B    => IN_B(i),

        OUT_Y   => out_x_i(i)
    );
end generate;
```

上記の例では`generate`文による繰り返しをしているが, これは後述する. コンポーネント化されるエンティティはその性質上繰り返し文との相性が良い. このため接続先の信号も配列とするなど繰り返し文を使いやすいようにすると良い.

## ステートマシン

ステートマシンの例を以下に示す. 基本的には順序回路である.

```VHDL
process (CLK, nRST) begin
    if (nRST = '0') then
        main_st <= WakeUp;
    elsif (CLK'event and CLK = '1') then
        case (main_st) is
        -- Device wake up --
            when WakeUp =>
                if (INIT_STR = '1') then
                    main_st <= Init;
                else
                    main_st <= main_st;
                end if;
        -- Initialization --
            when Init =>
                main_st <= Idle;
        -- State A --
            when StateA =>
                if (INIT_STR = '1') then
                    main_st <= Init;
                elsif (cnt_i = CntNum) then
                    main_st <= StateB;
                else
                    main_st <= main_st;
                end if;
        -- State B --
            when StateB =>
                if (INIT_STR = '1') then
                    main_st <= Init;
                elsif (PLS = '1') then
                    main_st <= TurnAround;
                else
                    main_st <= main_st;
                end if;
        -- Turn around --
            when TurnAround =>
                main_st <= Idle;
        -- Other --
            when others =>
                main_st <= Idle;
        end case;
    end if;
end process;
```

ステートマシンにはMealyマシンとMooreマシンとが存在する[[1](mark_vhdl)]\(p.93). この例では`INIT_STR`や`PLS`によって出力信号が変化するとMealyマシンとなる. 一般的にMooreマシンで設計することが好ましいとされる.

## 繰り返し文

HDLにおける繰り返し文はC言語のようなプログラム記述言語とは異なり, 繰り返し文中の回路を複数生成する. 組み合わせ回路と順序回路で文法は異なるが, 同じように扱う.

### 組み合わせ回路

コンポーネント接続の項でも紹介したが, 組み合わせ回路では`for generate`文によって繰り返し文を記述する. `for generate`文にはコンポーネントと同様にラベルが必要なため, 先頭に`ARY_`を付ける. コンポーネントと同様にエンティティの名前をそのまま使うか接続する信号名をそのまま使う.

### 順序回路

順序回路の内部では`loop`文を使って繰り返し文を記述できる. 一番外側で`loop`文を使った場合は組み合わせ回路の`for generete`文と同じになる. つまり以下の二つの例は同等である.

**`loop`文による繰り返し**

```VHDL
process (CLK, nRST) begin
    for i in cnt_vec'range loop
        if (nRST = '0') then
            cnt_vec(i) <= (others => '0');
        elsif (CLK'event and CLK = '1') then
            if (cnt_vec(i) = X"F") then
                cnt_vec(i) <= (others => '0');
            else
                cnt_vec(i) <= cnt_vec(i) + 1;
            end if;
        end if;
    end loop;
end process;
```

**`for generate`文による繰り返し**

```VHDL
ARY_CNT_VEC : for i in cnt_vec'range generate
    process (CLK, nRST) begin
        if (nRST = '0') then
            cnt_vec(i) <= (others => '0');
        elsif (CLK'event and CLK = '1') then
            if (cnt_vec(i) = X"F") then
                cnt_vec(i) <= (others => '0');
            else
                cnt_vec(i) <= cnt_vec(i) + 1;
            end if;
        end if;
    end process;
end generate;
```

`loop`文による繰り返しでは順序回路のどこでも使えるため, 一部を繰り返しにするという使い方も可能である.

```VHDL
process (CLK, nRST) begin
    if (nRST = '0') then
        sig <= (others => '0');
    elsif (CLK'event and CLK = '1') then
        for i in sig'range loop
            if (SET(i) = '1') then
                sig(i) <= '1';
            end if;
        end loop;
    end if;
end process;
```

## メモリ

メモリはほとんどIPを使用するが, IPに依存しない場合は自分で記述する必要がある. メモリ以外のIPにも言えることだが, その場合は[[4](quart_hndbk)]の12. Recommended HDL Coding Stylesに従って記述する必要がある.

# 参考

[[1](mark_vhdl)] VHDLデジタル回路設計 標準講座, Mark Zwolinski, 翔泳社, 2007  
[[2](starc_rtl)] RTL設計スタイルガイド VHDL編, （株）半導体理工学研究センター, 2004  
[[3](hase_hard)] 改訂 VHDLによるハードウェア設計入門, 長谷川 裕恭, 2015  
[[4](quart_hndbk)] Quartus II Handbook Volume 1: Design and Synthesis, [https://www.intel.com/content/dam/www/programmable/us/en/pdfs/literature/hb/qts/qts_qii5v1.pdf](https://www.intel.com/content/dam/www/programmable/us/en/pdfs/literature/hb/qts/qts_qii5v1.pdf), Intel, 2014  