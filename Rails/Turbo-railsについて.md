Turboの導入  
Gemfileに記述して、dockerでインストール

【gem'turbo-rails'】  
Railsアプリを高速かつインタラクティブにするためのgem  
主に下記3機能を有している  
・Turbo Drive:リンクやフォーム送信を自動的にキャプチャし、ページ全体の再読み込みを避ける  
・Turbo Frames:ページの特定部分だけを動的に更新する  
・Turbo Streams:リアルタイムでページの一部を更新し、サーバーからのデータを即時にUIに反映させる  

【Turbo Streamの代表的なアクション】  

【Append】  
指定した要素の内部に新しいコンテンツを追加できる。  
```
<%= turbo_stream.append "comments" do %>
  <%= render @comment %>
<% end %>
```
上記はcommentsというIDを持つ要素の内部に@commentを追加している。  
これにより、新しいコメントがリストの最後に追加される。

【Prepend】  
指定した要素の内部の"最初"に新しいコンテンツを追加できる。  
```
<%= turbo_stream.prepend "comments" do %>
  <%= render @comment %>
<% end %>
```  
上記もcommentsというIDを持つ要素の内部に@commentを追加している。  
これにより、新しいコメントがリストの最初に追加される。  

【Replace】(カリキュラム：ブックマークボタンのajax化)  
指定した要素を完全に置き換える。  
```
<%= turbo_stream.replace "comment_#{@comment.id}" do %>
  <%= render @comment %>
<% end %>
```  
上記の場合、comment_#{@comment.id} という ID を持つ要素を、@commentで置き換えている。  
これにより、編集後のコメントが元のコメントと置き換わる。  

【Update】  
指定した要素の内容を更新する。  
```
<%= turbo_stream.update "comment_likes_#{@comment.id}" do %>
  <%= @comment.likes_count %>
<% end %>
```  
上記は、comment_likes_#{@comment.id}というIDを持つ要素の内容を、@comment.likes_count で更新している。  
これにより、いいね数がリアルタイムで更新される。  

【Remove】  
指定した要素を削除できる  
`<%= turbo_stream.remove "comment_#{@comment.id}" %>`  
上記は、comment_#{@comment.id} という ID を持つ要素を削除している。  
これにより、指定したコメントが DOM から削除される。  
なお、""内はRubyによる文字列展開をしているだけなので、  
これを構文としてそのまま使わないようにすること。

【Before】  
指定した要素の直前に新しいコンテンツを追加する  
```
<%= turbo_stream.before "comment_#{@comment.id}" do %>
  <%= render @new_comment %>
<% end %>
```
comment_#{@comment.id} という ID を持つ要素の直前に、  @new_comment の部分テンプレートを追加する。  
これにより、新しいコメントが指定した位置の前に追加される。  

【After】  
指定した要素の直後に新しいコンテンツを追加  
```
<%= turbo_stream.after "comment_#{@comment.id}" do %>
  <%= render @new_comment %>
<% end %>
```
このコードは、comment_#{@comment.id} というIDを持つ要素の直後に、@new_comment の部分テンプレートを追加します。  
これにより、新しいコメントが指定した位置の後に追加  



※補足  
- append・`prepend`：指定した要素の「内側」に追加する。  
- before・`after`：指定した要素の「外側（前後）」に追加する。 
下記を例とした場合   
```
<div id="comments">
  <p>コメントA</p>
  <p>コメントB</p>
</div>
```
[append]  
```  
<div id="comments">
  <p>コメントA</p>
  <p>コメントB</p>
  <p>コメントC</p>
</div>
```  
[before]  
```
<p>コメントC</p>

<div id="comments">
  <p>コメントA</p>
  <p>コメントB</p>
</div>
```  
[prepend]   
```
<div id="comments">
  <p>コメントC</p>
  <p>コメントA</p>
  <p>コメントB</p>
</div>
```
[after]  
```
<div id="comments">
  <p>コメントA</p>
  <p>コメントB</p>
</div>

<p>コメントC</p>
```
