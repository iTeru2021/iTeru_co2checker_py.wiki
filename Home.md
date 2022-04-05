# *◆概要*
　会議室のCO2濃度がDBに格納されたのを受けてslack通知を行う関数

# *◆使用言語・バージョン*
　Python 3.9

# *◆処理内容*
　１．センサーからDynamoDBへデータがINSERTされた場合のみ以降の処理を実行
　<br><br>
　　★MODIFYおよびDELETEの場合は処理終了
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
　　★CO2濃度が1000以上の場合は項番３の処理へ
　<br><br>
　　a.DBに前回のCO2濃度を元にstatus(0：CO2濃度正常 or 1：CO2濃度異常)を持たせているため、
　<br>
　　　前回のstatusを取得する。
　<br><br>
　　b.取得したstatusが0の場合、何もしない。
　<br><br>
　　　★statusが1の場合、項番２－cの処理へ
　<br><br>
　　c.取得したstatusが1の場合、換気が完了した旨をslackに通知する。
　<br>
　　　またこの際、DynamoDBで管理しているstatusの値を0に更新する。
　<br><br>
　４．CO2濃度が1000以上の場合以下の処理を実行
　<br><br>
　　a.DBに前回のCO2濃度を元にstatus(0：CO2濃度正常 or 1：CO2濃度異常)を持たせているため、
　<br>
　　　前回のstatusを取得する。
　<br><br>
　　b.取得したstatusが0の場合、換気するようslackに通知する。
　<br>
　　　またこの祭、DynamoDBで管理しているstatusの値を1に更新する。
　<br><br>
　　　★statusが1の場合、項番３－cの処理へ
　<br><br>
　　c.取得したstatusが1の場合、何もしない。