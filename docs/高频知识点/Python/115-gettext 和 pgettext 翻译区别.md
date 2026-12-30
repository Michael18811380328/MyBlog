## 115-gettext 和 pgettext 翻译区别

gettext 是默认 django 翻译的函数，gettext('xxx') 返回一一对应的翻译

pgettext 是根据场景返回对应翻译结果，这种用于同一个英文存在歧义的情况，对应多个汉语意思

在 python 文件中可以传递2个参数

```python
from django.utils.translation import gettext, pgettext

gettext("Hello")
pgettext("noun", "View")
pgettext("verb", "View")
```

提取到 po 文件中，pgettext 会生成2个 `msgctxt` 字段，可以翻译成对应的意思，避免歧义

```text
msgctxt "noun"
msgid "View"
msgstr "视图"

msgctxt "verb"
msgid "View"
msgstr "查看"
```

​
