# Modelを作成
1. rails g model User name:stirng
1. rials g model Room name:string
1. rails g model UserRoom user:references room:references
1. rails g model Message content:string user:references room:references
1. rails db:migrate

