## 115-django fuzzy 翻译问题

**为什么 locale.make 会产生 fuzzy 标记？——造成部分翻译缺失？​**

locale.make 本身并没有专门生成 fuzzy 的逻辑。它调用 Django 的 makemessages，后者会让 gettext 将模板当前提取出的字符串与已有 PO 条目合并。合并时，如果 gettext 发现某条新字符串与旧 msgid 足够相似，就会猜测它们是同一条文案，并把旧条目迁移过来，同时标记 fuzzy，表示“这是自动匹配结果，需要人工确认”。

你这个提交正好符合这种情况。例如：

\- 旧文案：share libraries to a department

\- 新文案：share libraries with a department

改动很小，gettext 判断它们可能是同一条文案，于是保留旧条目的 msgstr，把新文案设为 msgid，并添加 #, fuzzy。

\- #| msgid 注释记录的是被匹配到的旧文案，便于人工比较。

\- msgstr 暂时还是旧文案，因此需要确认后再同步成新文案。

所以这是 PO 合并工具的自动迁移提示，不代表模板格式有问题，也不是 locale.make 对所有条目一律加了 fuzzy。文案变化较大时，gettext 可能无法匹配，结果会是新增一条空译文，而不是标为 fuzzy。

就当前脚本而言，locale.make 会把主 Seahub 翻译目录与 seahub/help 分开运行 makemessages；help 模板的文案变化由后一个命令处理。你确认并清理的条目与新 msgid 对齐后，只要模板英文不再变化，再运行合并通常不会重新产生这些 fuzzy 标记。如果英文文案后续再次修改，工具可能会再次猜测匹配并标记为 fuzzy。

因此，fuzzy 的处理原则是逐条审核，而不是全局删除：确认旧译文适用于新文案后，去掉标记并更新译文；如果不能确认，就保留标记让翻译人员处理。
