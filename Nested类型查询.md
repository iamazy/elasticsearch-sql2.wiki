### 1. elasticsearch-sql**最多只支持2层的nested类型嵌套**
为了表征nested path这个属性,采用 $ 符号指明 <br/>
nested path必须以 $ 在为nested类型的属性之前结尾（非常重要）<br/>
🐖：一个嵌套表达式最多包含2个$符号<br/>

比如mapping为
```json
"mappings": {
    "apple": {
        "properties": {
	    "productName": {
		"type": "string",
		"index": "not_analyzed"
	     },
	    "buyers": {
		"type": "nested",
		"properties": {
		    "buyerName": {
			"type": "string",
			"index": "not_analyzed"
		    },
		     "productPrice": {
			"type": "double"
		     },
                     "family":{
                        "type":"nested",
                        "properties":{
                            "son":{
                                "type":"keyword"
                            }
                        }
                    }
		}
	    }
        }
    }
}
```
nested的sql示例
```sql
select * from apple where $buyers.buyerName='小明'
select * from apple where $buyers$family.son='小小明'
```
