### 文字寄せ

でんでんランディングページは[Bootstap3](http://getbootstrap.com/)をベースにしているので、Bootstrapが定義するさまざまなクラスを使えます。例えば次のクラスを付与することで文字を寄せる方法を指定できます。

- [Alignment classes](http://getbootstrap.com/css/#type-alignment)

```html
<p class="text-left">左寄せ</p>
<p class="text-center">中央寄せ</p>
<p class="text-right">右寄せ</p>
```
### 綺麗な改行

見出しやリード文が1行に収まらない時に、言葉のキリの良い箇所で改行して貰いたい場合があります。文章を`span.inline-block`でグループ化すると日本語にとって自然な改行を実現することができます。

```html
<span class="inline-block">新しい</span><span class="inline-block">朝が来た。</span><span class="inline-block">希望の</span><span class="inline-block">朝だ。</span>
```

### 全角ダーシと罫線素片

フォントによっては連続する全角ダーシの間に隙間ができてしまうことがあります。代わりに横細線素片（`&#x2500;`）を使うと繋がった線が表示できます。

```html
――間があく
```

```html
&#x2500;&#x2500;間があかない
```


