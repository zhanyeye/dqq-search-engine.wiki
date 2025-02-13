Welcome to the dqq-search-engine wiki!
## 倒排索引value的设计
![image](https://github.com/user-attachments/assets/05656a7c-6ea0-4a9d-bf9a-808bcee4de27)

> 倒排索引的value除了可以存储文档id, 还可以存储位运算信息，方便过滤筛选。

在 bits 中存储doc的部分属性，遍历倒排索引时，可按bits完成部分筛选功能