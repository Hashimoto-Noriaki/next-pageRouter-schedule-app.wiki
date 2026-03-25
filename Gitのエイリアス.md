# g stやg brでgitコマンドを短縮する方法
git status や git branch を毎回打つのが面倒と感じたことはありませんか？
g st、g br のようにスペース区切りで短縮する方法を紹介します。
<h2>設定方法</h2>
<p><code>.zshrc</code> に以下を追記して反映させます。
<pre><code class="language-bash">cat &gt;&gt; ~/.zshrc &lt;&lt; 'EOF'
g() { git "$@"; }
EOF
source ~/.zshrc
</code></pre>
<p>これだけです。</p>
<h2>使い方の例</h2>
<p>以下はあくまで一例です。自分がよく使うコマンドに合わせてカスタマイズしてください。</p>

短縮コマンド | 実行されるコマンド
-- | --
g st | git status
g br | git branch
g sw | git switch
g ad | git add
g cm | git commit -m
g ps | git push
g pl | git pull


<p><code>g</code> の後ろにgitの省略形をそのまま続けるだけなので、覚えることも最小限です。</p>
<h2>コマンドの説明</h2>
<h3><code>g() { git "$@"; }</code></h3>
<p><code>g</code> という関数を定義しています。<code>"$@"</code> は渡された引数をすべてそのまま <code>git</code> に渡すという意味です。
これにより <code>g st</code> → <code>git st</code>（= <code>git status</code>）のように動作します。</p>
<h3><code>cat &gt;&gt; ~/.zshrc &lt;&lt; 'EOF' ... EOF</code></h3>
<p><code>~/.zshrc</code> に複数行をまとめて追記するコマンドです。<code>&gt;&gt;</code> は上書きではなく末尾への追記です。</p>
<h3><code>source ~/.zshrc</code></h3>
<p><code>.zshrc</code> の変更を現在のターミナルに即時反映させるコマンドです。ターミナルを再起動しても同じ効果があります。</p></body></html>