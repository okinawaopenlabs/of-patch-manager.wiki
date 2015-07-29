物理リンク切断

- - -
#####URI  
`http://<OF-Patch Manager IP address>:<port>/ofpm/physical_topology/disconnect`  

* * *
#####Method
|Method name|Description|
|---|---|
|POST|物理リンク切断|

* * *
#####Request parameters（POST）  

|Parameter Name|Value|Description|
|---|---|---|
|links|-||
|　band|帯域幅を指定||
|　link|-||
|　　deviceName|デバイス名||
|　　portName|ポート名||
|　　portNumber|ポート番号||

* * *
#####Request parameters（GET）			
※None parameter

* * *
#####Request sample（POST）

`http://127.0.0.1:18080/ofpm/physical_topology/disconnect`  

    {  
        links:[  
          {  
          link:[  
              {  
                  deviceName:"ooltss",  
                  portName:"eht0"  
              },  
              {  
                  deviceName:"C-Plane_SW01",  
                  portName:"eth-0-23"  
              }  
           ]  
         }  
      ]  
    }  


* * *
#####Response（POST）
|Parameter name|Value|Description|
|---|---|---|
|status|HTTPステータスコード||
|message|HTTPメッセージ|エラーメッセージが格納される。|

* * *
#####Response sample（POST）
    {  
      status:200  
    }  
