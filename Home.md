# *◆概要*
　会議室のCO2濃度がDBに格納されたのを受けてslack通知を行う関数

# *◆使用言語・バージョン*
　Python 3.9

# *◆処理内容(メイン)*
　１．センサーからDynamoDBへレコードがINSERT(挿入)された場合のみ以降の処理を実行
　<br><br>
　　★レコードのMODIFY(変更)およびDELETE(削除)の場合は処理終了
　<br><br>
　２．センサーから格納された値のうちdatatypeがCO2の場合のみ処理を実行
　<br><br>
　　★datatypeがCO2以外の場合は処理終了
　<br><br>
　　※当関数はDynamoDBでデータが格納されたのを受けて実行される。
　<br>
　　　DynamoDBへは人感センサーやドアセンサーのデータも格納されるため、
　<br>
　　　datatypeでCO2センサーにより格納されたということを判定する。
　<br><br>
　３．CO2濃度が1000未満の場合以下の処理を実行
　<br><br>
　　★CO2濃度が1000以上の場合は項番４の処理へ
　<br><br>
　　a.DBに前回のCO2濃度を元にstatus(0：CO2濃度正常 or 1：CO2濃度異常)を持たせているため、
　<br>
　　　前回のstatusを取得する。
　<br><br>
　　b.取得したstatusが0の場合、何もしない。(前回CO2濃度が正常、今回CO2濃度が正常のパターン)
　<br><br>
　　　★statusが1の場合、項番３－cの処理へ
　<br><br>
　　c.取得したstatusが1の場合、換気が完了した旨をslackに通知する。(前回CO2濃度が異常、今回CO2濃度が正常のパターン)
　<br>
　　　★slack通知の関数は『処理内容(サブ・slack通知する関数)』を参照。
　<br><br>
　　　またこの際、DynamoDBで管理しているstatusの値を0に更新する。
　<br><br>
　４．CO2濃度が1000以上の場合以下の処理を実行
　<br><br>
　　a.DBに前回のCO2濃度を元にstatus(0：CO2濃度正常 or 1：CO2濃度異常)を持たせているため、
　<br>
　　　前回のstatusを取得する。
　<br><br>
　　b.取得したstatusが0の場合、換気するようslackに通知する。(前回CO2濃度が正常、今回CO2濃度が異常のパターン)
　<br>
　　　★slack通知の関数は『処理内容(サブ・slack通知する関数)』を参照。
　<br><br>
　　　またこの祭、DynamoDBで管理しているstatusの値を1に更新する。
　<br><br>
　　　★statusが1の場合、項番４－cの処理へ
　<br><br>
　　c.取得したstatusが1の場合、何もしない。(前回CO2濃度が異常、今回CO2濃度が異常のパターン)

# *◆処理内容(サブ・slack通知する関数)*
　引数：argStr(通知するメッセージ内容),url(各センサーごとのwebhookURL)
　<br><br>
　１．slack通知するユーザ名と引数argStrで取得した通知するメッセージ内容をsend_textに設定し、jsonに変換。
　<br><br>
　２．send_textの値を引数urlで指定されたurl宛にPOST送信。
　<br>

# *◆処理内容(サブ・各センサーごとのwebhookURLを取得する関数)*
　引数：sensorid(センサーID)
　<br><br>
　１．センサーIDごとにwebhookURLを設定
　<br><br>
　　　※例えばセンサーIDがBCSL01の場合は、https://hooks.slack.com/services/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を指定

# *◆その他参考URL*

　・DynamoDBストリームをLambdaで処理した
　　<br>
　　https://qiita.com/segawa/items/5c6d418019e0ca931dff
　　<br><br>
　・Slack での Incoming Webhook の利用
　　<br>
　　https://slack.com/intl/ja-jp/help/articles/115005265063-Slack-%E3%81%A7%E3%81%AE-Incoming-Webhook-%E3%81%AE%E5%88%A9%E7%94%A8
　　<br><br>
　・SlackのWebhook URL取得手順
　　<br>
　　https://qiita.com/vmmhypervisor/items/18c99624a84df8b31008
　　<br><br>