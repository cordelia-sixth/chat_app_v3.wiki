# Modelを作成
1. rails g model User name:stirng
1. rials g model Room name:string
1. rails g model UserRoom user:references room:references
1. rails g model Message content:string user:references room:references
1. rails db:migrate

Userは複数のUserRoomを持つ


Messageは1人のUserを持ち、1つのRoomを持つ

# Controllerを作成
$ rails g controller rooms index show
* index: 自分が所属するルーム一覧
* show: ルームを表示
* routes.rbを編集

# メッセージを送信
Ajaxで送信していく

message controllerを作成


```
Rails.application.routes.draw do
  resources :users, only: [] do
    resources :rooms, only: [:index, :show]
  end
end
```

resourcesをネストするときに、親コントローラーのrouteは必要ないときは空の配列を渡す。

<br>

app/controller/rooms_controller.rb を編集

```
class RoomsController < ApplicationController
  # 現在のユーザを取得する
  brefore_action :set_user only: [:index, :show]


  # 現在のユーザが持つルーム一覧を取得
  def index
    @rooms = @user.room.all
  end

  # 現在のユーザが持つ特定のルームを取得
  def show
    @room = @user.rooms.find(params[:id])
  end

  private
    # 現在のユーザを取得
    def ser_user
      @user = User.find(params[:id])
    end
end
```

# Viewを作成
* app/views/rooms/index.html.erb
* app/views/rooms/show.html.erb
* app/views/messages/_message.html.erb

# ActionCableを使う
Channelを作成
クライアント処理側からサーバー処理側へパラメータを送る

# チャットルームとストリームを紐づける




