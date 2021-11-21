*详情请参考源码*
## 文件（夹）相关
### 重命名
- `rename_file`: 重命名文件（夹）
```python
from aligo import Aligo
ali = Aligo()
new_file = ali.rename_file('<file_id>', 'new_name')
print(new_file.name)
```
- `batch_rename_files`: 批量重命名文件（夹）
