Modelを作成
rails g model User name:stirng
rials g model Room name:string
rails g model UserRoom user:references room:references
rails g model Message content:string user:references room:references
rails db:migrate

