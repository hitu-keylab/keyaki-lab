---
layout: default
title: プライバシーポリシー
permalink: /privacy/
---

## Google Analytics の利用について

当サイトでは，利用者の閲覧状況を統計的に把握し，
サイトの改善に役立てるため，Google Analytics を利用しています．

Google Analytics は Cookie を使用し，閲覧ページや
アクセス元などの情報を収集します．
当サイトでは，氏名やメールアドレスなど，
個人を直接特定する情報を Google Analytics に送信することや，
広告目的での利用は行いません．

Google によるデータの取り扱いについては，
[Google のプライバシーに関する説明](https://policies.google.com/technologies/partner-sites?hl=ja)
をご参照ください．

## アクセス解析の設定

以下のボタンから，このブラウザでのアクセス解析を停止・再開できます．

<div class="buttons">
    <button class="button"
        onclick="localStorage.setItem('analyticsConsent', 'denied'); location.reload();">
        アクセス解析を停止する
    </button>
    <button class="button"
        onclick="localStorage.removeItem('analyticsConsent'); location.reload();">
        アクセス解析を再開する
    </button>
</div>

<p id="analyticsStatus"></p>

<script>
    document.getElementById('analyticsStatus').textContent =
        localStorage.getItem('analyticsConsent') === 'denied'
        ? '現在の設定：アクセス解析は無効です．'
        : '現在の設定：アクセス解析は有効です．';
</script>

## 大学のプライバシーポリシー

- [一橋大学のプライバシーポリシー](https://www.hit-u.ac.jp/function/privacy_policy.html)
- [ソーシャル・データサイエンス学部・研究科のプライバシーポリシー](https://www.sds.hit-u.ac.jp/privacy/)
