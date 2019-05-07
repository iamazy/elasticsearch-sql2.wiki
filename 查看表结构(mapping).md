因为这一功能实在太过于简单，主要提供在kibana中查看<br/>(但是elasticsearch-sql使用代码也可以,只不过要结合elasticsearch的rest client)<br/>

🐖：使用isql插件在kibana中查看

### 1. 查看index mapping
```json
POST _isql
{
    "sql":"desc apple"
}
```

### 2. 查看field mapping
```json
POST _isql
{
    "sql":"desc apple/productName"
}
```

