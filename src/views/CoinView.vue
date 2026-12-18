<!-- [COIN] コインページ（2026-12-18 追加）
     このテンプレートにはアカウント機能が無いため、現状は説明のみ。
     アカウント機能（php/functions/authAccountforUse.php 等）を追加したら
     共通ベースの CoinPanel をここに置く。無効化はこのファイルと
     ルーター側の [COIN] ブロックをコメントアウトするだけ。 -->
<template lang="pug">
.coin-page
  h1 コイン
  p 毎日初回ログインでログインボーナス500コイン、招待コード特典が使える共通ベース（php/functions/coin.php）が入っています。
  p アカウント機能を追加すると残高・ログボ・招待コードが表示できるようになります。
</template>
