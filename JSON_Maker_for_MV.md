> ## 説明

* プロジェクトフォルダ配下の各素材フォルダ(bgm,pictures等)に入っている全ファイルを探索し、素材名一覧のJSONファイルを生成します。
 
![](https://f4203963eb888c8f2e98ad9045f2b89e6c141ee1.googledrive.com/host/0BxiSZT-B8lvFOUFhVTF6VjNnUGc/GitHub_image/JSON_Maker_for_MV1.png)

<br>

> ## 使用方法

1. ZIPファイルから解答した「JSON Maker for MV.exe」をダブルクリックして実行してください。

![](https://f4203963eb888c8f2e98ad9045f2b89e6c141ee1.googledrive.com/host/0BxiSZT-B8lvFOUFhVTF6VjNnUGc/GitHub_image/JSON_Maker_for_MV2.png)

2. 上部の対象にするフォルダと拡張子の有無を選択して、「プロジェクト」ボタンをクリックします。

![](https://f4203963eb888c8f2e98ad9045f2b89e6c141ee1.googledrive.com/host/0BxiSZT-B8lvFOUFhVTF6VjNnUGc/GitHub_image/JSON_Maker_for_MV3.png)

3. 対象のプロジェクトフォルダを選択してください。(プロジェクトファイルが入っているところ)

![](https://f4203963eb888c8f2e98ad9045f2b89e6c141ee1.googledrive.com/host/0BxiSZT-B8lvFOUFhVTF6VjNnUGc/GitHub_image/JSON_Maker_for_MV4.png)

4. 「書き出し先」が自動的に入るので、必要ならば「書き出し先」ボタンを押して修正してください。

![](https://f4203963eb888c8f2e98ad9045f2b89e6c141ee1.googledrive.com/host/0BxiSZT-B8lvFOUFhVTF6VjNnUGc/GitHub_image/JSON_Maker_for_MV5.png)

5. 「書き出し先」に問題がなければ、「JSON書出」ボタンを押してください。

![](https://f4203963eb888c8f2e98ad9045f2b89e6c141ee1.googledrive.com/host/0BxiSZT-B8lvFOUFhVTF6VjNnUGc/GitHub_image/JSON_Maker_for_MV6.png)

6. 「作成完了」の画面が出たら「OK」を押して終了です。

![](https://f4203963eb888c8f2e98ad9045f2b89e6c141ee1.googledrive.com/host/0BxiSZT-B8lvFOUFhVTF6VjNnUGc/GitHub_image/JSON_Maker_for_MV7.png)

7. 「JSON書出」に作成されたJSONファイルの中身が表示されます。

![](https://f4203963eb888c8f2e98ad9045f2b89e6c141ee1.googledrive.com/host/0BxiSZT-B8lvFOUFhVTF6VjNnUGc/GitHub_image/JSON_Maker_for_MV8.png)

<br>

> ## JSONファイルの使用用途

作成されたJSONファイル自体は単体では役に立ちません。
プラグインなどでJSONファイルをロードすると、ゲーム内のグローバル変数として扱うことができます。
※画像では分かりやすいようにコアスクリプトに直接追加しています。

ですので、例えば以下のような用途などでプラグインを作成する際の支援として使うことを想定しています。

* 音楽や動画のランダム再生を行う。
* ゲーム内で流す音楽を一覧から選択させる。
* 画像名をパーツごとにより分けさせて選択できるお着替えシステムを構築する。
* プロジェクト全体の素材のプリロードを行う。

![](https://f4203963eb888c8f2e98ad9045f2b89e6c141ee1.googledrive.com/host/0BxiSZT-B8lvFOUFhVTF6VjNnUGc/GitHub_image/JSON_Maker_for_MV2-1.png)

![](https://f4203963eb888c8f2e98ad9045f2b89e6c141ee1.googledrive.com/host/0BxiSZT-B8lvFOUFhVTF6VjNnUGc/GitHub_image/JSON_Maker_for_MV2-2.png)
