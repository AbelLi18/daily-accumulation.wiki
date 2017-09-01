# 前端小技巧

## CSS3计算calc和vw单位巧妙实现滚动条出现页面不跳动
[避免页面偏振](http://www.zhangxinxu.com/wordpress/2015/01/css-page-scrollbar-toggle-center-no-jumping/)

[弹窗的实现](http://yujiangshui.com/review-how-to-make-popup-mask-effect/)


    @media screen and (min-width: 1150px) {
        .wrap-outer {
           margin-left: calc(100vw - 100%);
        }
    }

## 过长强制换行

[区别](http://www.zhangxinxu.com/wordpress/2015/11/diff-word-break-break-all-word-wrap-break-word/)

word-break:break-all正如其名字，所有的都换行。毫不留情，一点空隙都不放过。

word-wrap:break-word则带有怜悯之心，如果这一行文字有可以换行的点，如空格，或CJK(Chinese/Japanese/Korean)(中文/日文/韩文)之类的，则就不打英文单词或字符的主意了，让这些换行点换行，至于对不对齐，好不好看，则不关心，因此，很容易出现一片一片牛皮癣一样的空白的情况。

## 多行结尾显示...

[WebKit的CSS扩展](http://www.css88.com/webkit/-webkit-line-clamp/)

    overflow : hidden;
    text-overflow: ellipsis;
    display: -webkit-box;
    -webkit-line-clamp: 2;
    -webkit-box-orient: vertical;

## angularjs 高亮搜索结果

[搜索关键字高亮示例](http://www.jb51.net/article/109081.htm)

$& 表示取正则匹配到的, 并且结合[ng-bind-html](http://www.runoob.com/angularjs/ng-ng-bind-html.html)将内容绑定到 HTML 元素上

    var regex = new RegExp(search, 'gi')
    var result = text.replace(regex, '<span class="highlightedText">$&</span>');
    return $sce.trustAsHtml(result);


## 背景颜色渐进

background: linear-gradient(to right, rgba(199, 37, 44, 0.8), rgba(213, 89, 46, 0.8));

或者直接放合适的图片