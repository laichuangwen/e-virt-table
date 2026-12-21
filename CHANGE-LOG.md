Vx.x.x(TPL)
-   Breaking Changes
-   Feature
-   Bug Fixes
-   Performance Improvements
-   Style changes
-   Dependencies Changes
-  

V1.4.19
### Feature
- fix: 修复查找器查找表头不全问题

V1.4.18
### Feature
- fix: 修复虚拟行边界处方向键向上移动卡住

V1.4.17
### Feature
- fix:复制功能发布到服务器上如果不是https 浏览器无法复制
  
V1.4.16
### Feature
- fix: 修复validateFields校验时tree类型有错误没有展开

V1.4.15
### Feature
- fix: 精度超出限制未参与最大最小值判断问题

V1.4.14
### Feature
- feat(TextSelector): 增强文本选择逻辑，以处理跨单元格场景
- feat: 在column列配置中增加 beforeValueChange 函数

V1.4.13
### Feature
- fix:选中文本居中问题
- fix:修复mac快捷横向滚动问题



V1.4.12
### Feature
- fix(CellImage): 修正图标偏移问及文本居中问题
- feat:只读列支持方法控制
- feat:在config中增加启用只读单元格校验配置
- 增加batchSetItemValue，setItemValue，setItemValueByEditor参数checkReadonly参数支持只读数据更改

V1.4.11
### Feature
- fix:修复validateChangedData失效问题
- feat:拓展valueChange里可回调errorTip


V1.4.10
### Feature
- feat:固定列阴影支持自定义颜色和宽度


V1.4.9
### Feature
- fix:修复调整列宽分割线颜色fixed时的bug
- fix:解决自定义编辑器时聚焦出现错位问题

V1.4.8
### Feature
- feat: `ROW_KEY` 支持方法形式，返回行唯一标识（统一转为字符串）
- feat: 优化查找器
- fix:修复index类型还有输入背景色
  

V1.4.7
### Bug Fixes
- fix:修复边框问题，拓展无边框调整提示线
  

V1.4.6
### Bug Fixes
- fix:修复编辑变动后校验没有提示
- feat:body和header footer的边框颜色可配置；
- feat:添加canValueChange，valueChange，方便更改值

V1.4.5
### Bug Fixes
- feat:添加排序图标类型，支持排序图标上下左右点击切换不同的排序
- feat:添加formatterSelectorValue 支持格式化复制内容

V1.4.4
### Bug Fixes
- feat:移除表格缩放功能
- fix: 修复dom 格子时 inner scrollbar不可滚动

V1.4.3
### Bug Fixes
- fix:解决展开tree时加载数据会收缩
- fix: 表头选中和文字重合
- feat:添加边框配置功能
- feat:添加滚动条样式配置

V1.4.2
### Bug Fixes
- fix:修复拓展表头选中文字导致不能多选表头
- fix: 调整文本选择器的选区矩形位置，使视觉上更对齐
- feat:添加表格缩放功能
  
V1.4.1
### Bug Fixes
- fix:修复不聚焦单元格就复制不了选中的文字
- feat:添加表头和合计也可以复制文本

---  
V1.4.0
### Bug Fixes
- refactor: 抽离SVG图标方便拓展
- feat:添加文本选择
- feat:添加行拖拽
- feat:支持语言切换
- feat:数字类型支持精度
---  

V1.3.26
### Bug Fixes
- fix: 查找器查不到最后一行数据
---  

V1.3.25
### Bug Fixes
- fix:解决聚焦后按shift左右滚动不了
- chore: update vite to version 6.4.2
---  

V1.3.24
### Bug Fixes
- fix:修复编辑器不是文本输入类型定位错误及不可输入筛选
- feat: 为header和body添加可自定义的右键菜单支持
- feat:添加canvas渲染和dom共存配置
---  

V1.3.23
### Bug Fixes
- fix:解决合并单元格编辑问题
---  

V1.3.22
### Bug Fixes
- fix:修复多选隐藏表头
- fix:优化编辑器体验性问题
---  
V1.3.21
### Bug Fixes
- fix:化编辑器聚焦逻辑
- fix:更新编辑器的样式
---  

V1.3.19
### Bug Fixes
- fix:修复表格选中格子不在当前屏幕后，粘贴会乱滚动
---  

V1.3.18
### Bug Fixes
- feat:添加只读Cell不校验
- fix:修复合并单元格时autoHeight计算行高错误及合并单元格编辑时高度只增不减
- fix: 修复hoverIconClick框选选和填充时,鼠标在图标上会触发
---  

V1.3.17
### Bug Fixes

- fix:修复MutationObserver只改文本不改结构高度不会重新算
---  
V1.3.16
### Bug Fixes

- fix:修复键盘NumpadEnter不生效
- fix:优化自动行高逻辑去除记录高度属性默认内部动态算
- feat:添加showColumns、fixedColumns方法
---  
V1.3.15
### Bug Fixes

- fix:修复doneEdit后编辑器没有被遮住
---  

V1.3.14
### Bug Fixes

- feat:数字类型编辑器添加提示
- fix:解决空数据时编辑器还存在
- fix:body数据量少时点击body空白位置，编辑器没有关闭
- fix:优化自适应高度出现抖动或错位问题及覆盖层丢失问题
- fix:覆盖层Cell偏移1px问题
---  

V1.3.13
### Bug Fixes

- fix:修复多级表头隐藏所有末级父级不隐藏导致选择器多一条选中线

---  

V1.3.12
### Bug Fixes

- feat:多级表头已隐藏可点击父级显示
- feat:添加表格查找器
- docs:更新查找文档

---  

V1.3.10
### Bug Fixes

- feat:支持树形子项可以设置key名称
- fix:修复动态更改多级表头覆盖层高度错乱问题

---  

V1.3.9
### Bug Fixes

- feat:内置支持覆盖层
- feat:拓展清空改变值方法
- fix:优化渲染修复渲染时覆盖层偶现错乱问题
- fix:修复拖拽更改表头宽度，重置表头不能恢复问题

---  

V1.3.8
### Bug Fixes

- feat:添加个containerResize事件
- fix:修复中文输入时，首字符不会触发输入法
- feat:支持配置记录最大行高
- fix:优化填充限制逻辑
- fix:优化hoverIconClick事件

---  

V1.3.6
### Bug Fixes

- feat:设置错误支持用rowkey设置
- fix:修复样式没写前缀导致篡改业务系统样式

---  

V1.3.5
### Bug Fixes

- fix:解决vue2中循环引用卡顿问题，更改生成列方法移除内部深拷贝方法
- fix:添加getValidator判空处理
- fix:优化空编辑器编辑逻辑
---  

V1.3.4
### Bug Fixes

- fix:处理自定义表头大数据出现性能卡顿问题
- feat:添加列调整宽度文本可控制显示
- feat:chang回调，改变值时changeItem添加errorTip标识
- fix:修复深拷贝支持正则
---  

V1.3.3
### Bug Fixes

- fix:空数据时去除body的fixed阴影
- fix:修复双击事件重绘导致失效
- fix:编辑时hover图标不隐藏
---  

V1.3.2
### Bug Fixes

- fix:修复所有列为widthFillDisable时表格没有滚动条
- fix:修复拖宽度提示手势错位bug
- fix:修复多级表头不是同级也提示可移动
- fix:修复右键多个子项时hover会叠加
- feat:自定义表头隐藏改为多级
- fix:解决自定义表头Converting circular structure to JSON的bug
---  

V1.3.1
### Bug Fixes

- feat: draw函数性能优化,减少重复执行带来的性能损耗
- refactor:禁用拖拽改为dragDisabled
- feat:添加禁用fixed操作
- feat:添加禁用列隐藏
- fix:移动提示宽度取整
---

V1.3.0
### Bug Fixes

- feat: 内置自定义表头
- feat: 添加拖拽表头
- fix: 右键菜单支持多级
- feat: footer溢出提示

---

V1.2.35
### Bug Fixes
- fix: 修复树形选择取消子节点勾选,父节点勾选状态未更新问题 
---

V1.2.34
### Bug Fixes

- fix: 修复当一个树形节点有大量的子节点时,选中父节点卡顿严重
- feat: cell支持设置font样式
- fix: 优化右键菜单元素插入dom操作
- fix: 修复unbind时对象固定为window,实际上没有完成unbind的问题

---

V1.2.33
### Bug Fixes

- feat:添加maxLineClampHeader支持表头多行文本溢出
- fix:优化多行文本溢出逻辑
- fix:优化换行的阈值问题
- fix:抽离选择器移动及合并数据关联全选行列性能问题
- docs:更新文档
---

V1.2.32
### Bug Fixes

- feat:添加必填*配置颜色
- fix:setLoading不生效
- fix:#92动态修改调整行列无效
- fix:修复设置maxLineClamp导致verticalAlign=bottom 计算错误
- feat:可以调整checkbox的边框颜色,及拓展部分图标也可也控制颜色
- fix:column.title没设置会出现undefined
- fix:type='selection' title='' 的列过窄会出现tooltip

---

V1.2.31
### Bug Fixes
- fix:修复title传数字会出现异常

---

V1.2.30
### Bug Fixes
- fix:添加多行文本缓存优化多行文本的性能

---

V1.2.29
### Bug Fixes
- fix:修复多个dom自动行高没有生效
- fix:优化自动行高dom会闪
- feat:添加必填标识

---

V1.2.28
### Bug Fixes
- feat: 支持多行显示
- feat: 支持多行溢出截取
- feat: 支持自适应行高
- fix:优化排序图标位置算法

---

V1.2.27
### Bug Fixes

- fix:修复合并单元格不能选中

---

V1.2.26
### Bug Fixes

- fix:修复添加排序功能导致validate失效问题

---

V1.2.25
### Bug Fixes

- fix:修复合并单元格编辑时编辑不更改数据也会触发change事件

---

V1.2.24
### Bug Fixes
- feat: 添加表头排序功能
- docs: 更新文档
---

V1.2.23
### Bug Fixes
- feat: 添加tree层级线
- fix: 修复默认没有设置css变量时导致传递config空
- docs: 更新文档
---

V1.2.22
### Bug Fixes
- feat: 添加tree-selection和selection-tree类型支持树形选择
- feat: 添加COLUMNS_ALIGN，COLUMNS_VERTICAL_ALIGN 全局可控制
---

V1.2.21
### Bug Fixes
- fix: 修复校验器，非必填时自定义校验方法失效
---

V1.2.20
### Bug Fixes
- fix: 废除批量设置值支持只读，变更为通过BEFORE_VALUE_CHANGE_METHOD进行更改，支持只读值更改
- fix: 优化验证逻辑修复非必填时返回错误
---

V1.2.19
### Bug Fixes
- feat: 优化批量设置值的方法，支持只读设置方法
- feat: 添加清除可以编辑cell数据方法
---

V1.2.18
### Bug Fixes
- fix: 解决选择和tree导致的内存泄漏 #73
- feat: 添加选择器值类型支持，更新相关逻辑以处理displayText和value
---

V1.2.17
### Bug Fixes
- refactor:重构校验器，剔除async-validator
- fix: 添加config类型提示
---

V1.2.16
### Bug Fixes
- fix: 修复loadConfig，filterMethod会清除校验错误信息及已经改变值
- fix: 修复tree校验错误时不回展开
---

V1.2.15
### Bug Fixes
- fix: 修复初始化列宽为null时滚动条计算错误
- fix: 优化tooltip功能，添加表头tooltip
---

V1.2.14
### Bug Fixes
- fix: 修复dom选中时不能复制
---

V1.2.13
### Bug Fixes
- fix: 加载数据不清除提示
docs: 添加hover编辑图标文档例子
---

V1.2.12
### Bug Fixes
- fix: 优化多选清除
---

V1.2.11
### Bug Fixes
- fix: 废除ENABLE_RESERVE_SELECTION属性，默认支持跨页选
- fix: 在handleContextMenu中添加preventDefault以防止默认右键菜单
- feat: 添加列宽度的最小和最大限制
- fix: 修复tree重新加载数据会恢复初始状态
- fix: 修复列宽调整后双击错乱
- feat: 添加获取高亮行功能并更新相关逻辑
---

V1.2.10
### Bug Fixes
fix: 浏览器修复部分缩放canvas字体会糊
---

V1.2.9
### Bug Fixes
- fix: 主题css字体样式失效
- feat: body,footer文本颜色配置
---

V1.2.8
### Bug Fixes
- fix: 修复tree溢出文本显示的错误
- docs: 更新ENABLE_HISTORY默认值为false
- docs: 更新tree文档
---

V1.2.7
### Bug Fixes
- fix:修复过滤数据后，编辑数据会错乱
---

V1.2.6
### Bug Fixes
- fix: 去除复制粘贴剪切阻止默认行为
---

V1.2.5
### Bug Fixes
- fix: 修复css全局变量比config优先级
---

V1.2.4(废弃)
### Bug Fixes
- feat: 添加css全局变量及暗黑主题切换
- docs: 更新主题文档
---

V1.2.3
### Bug Fixes
- feat: 支持使用 Shift + Tab 键向左移动焦点
- feat: 支持使用 Tab 键在编辑状态下移动焦点
---

V1.2.2
### Bug Fixes
- fix:beforePasteDataMethod中添加textArr参数
- feat:添加onPastedDataOverflow方法回调
---

V1.2.1
### Bug Fixes
- fix: 优化空数据处理逻辑，调整高度计算并重新触发空状态事件
- fix:优化svg图片加载性能
- fix:添加passive去除阻止滚动警告
- fix:过滤数据方法没刷新数据
---

V1.2.0
### Bug Fixes
- fix:BODY_CELL_STYLE_METHOD 无法作用在index列
---

V1.1.9
### Bug Fixes
- fix:聚焦滚动问题
- fix:修复hover图标
---

V1.1.8
### Bug Fixes
- fix:解决type为number时change方法中触发全局校验会递归

---

V1.1.7
### Bug Fixes
- fix:合并单元格不能有placeholder
- fix:修复offHeight的位置错位
- fix:同给个页面两个table键盘输入会错乱
- fix:默认选择器为启用
  
---

V1.1.6
### Bug Fixes
- fix:解决selection性能问题
- fix:优化编辑提示图标，合并单元格场景
- feat:添加placeholder
- fix:editType为none时阻止hoverIconClick进入编辑
- 更新文档

---

V1.1.5
### Bug Fixes
- fix:添加selection缓存提升渲染速度
- fix:修复虚拟cell传row出错
- 更新文档

---

V1.1.4
### Bug Fixes
- fix:修复右fixed阴影1px问题
- fix:更改选择器和填充器的绘画逻辑修复线条存在点问题
- feat:添加selection跨页选
- feat:添加数字类型type

---

V1.1.3
### Bug Fixes
- fix:修复滚动条hover失效问题
- fix:修复Tooltip移到内容也会hide
- docs:更新文档
- 解决iframe下点击容器外不失焦
- fix:移动表头宽度和移动行高到滚动条的边界处理
- fix:单选ENABLE_SELECTOR_SINGLE下shift快捷选中也能多选
---

V1.1.2
### Bug Fixes
- fix:修复文本编辑器点击外层,没有选中一直回调
---

V1.1.1
### Bug Fixes
- fix:调整isTarget逻辑
- fix:修复文本编辑器点击外层不会清除选中
- feat:添加部分校验方法
- feat:change事件添加旧值
- feat:添加主动清除编辑器和选择器
---

V1.1.0
### Bug Fixes
- fix:调整按下esc键取消编辑
- fix:修复插槽情况下点击编辑需要点击两次
- fix:添加shift+enter向上移动并提交操作
- fix:更改enter向下移动并提交操作，而不是进入编辑
---

V1.0.9
### Bug Fixes
- 更改enter变成下一个，而不会是进入编辑状态
- 剔除isTrsut及文档
- 修复点击容器外选中不失去焦点
- 修复修复loadData后立刻scrollto性能问题
- 修复V1.0.8版本
---

V1.0.8
### Bug Fixes
- 废弃
---

V1.0.7
### Bug Fixes
- 废弃
---

V1.0.6
### Bug Fixes
- 修复loadData后立刻scrollto性能问题
- 修复loadData后立刻scrollto没有效果
- 添加编辑器批量设置值方法
- 修复容器宽高发生变化，表格没有触发更新宽高
---

V1.0.5
### Bug Fixes
- 修复移动端滚动条无法移动
- 修复滚动条iframe场景下抬起事件不触发导致的bug
- 修复选择器添加背景色样式不生效
- 修复editorType为none时选择器不会触发选中
- 修复配置svg不生效
- 文档更新
---

V1.0.4
### Bug Fixes
- 添加合并单元格数据关联及内置合并单元格工具类
- 拓展editorType可为none
- 拓展设置选择器之前的回调
- 拓展设置选中和填充之前的回调
---

V1.0.3
### Bug Fixes
- 修复边框溢出及滚动条偏移问题
---

V1.0.2
### Bug Fixes
- 修复搜索过滤后无法选中复制粘贴
- 修复多选滚动后点击表头选中会错选问题

---

V1.0.1
### Bug Fixes
- 修复调整位置时滚动位置错位
### Feature
- 添加footer可固定导表头下方

---