```javascript
Vuex:

storeとかactionsとかのことをオプションと呼ぶ。

store: 
・storeインスタンスはフロントのDBのようなもので1アプリケーションで1つしか作ってはいけない。
・ページをまたがって使うデータなどはstoreのstateに保持するが、一つページ内で一時的にしか使用しないデータは（inputに入力中のデータとかは）component内のdataに保持させる。
・データにアクセスするにはstateを使うとアクセスできる。
・データの更新はmutation以外から実行はしてはいけない。（データの更新が監視しにくくなる為）
・データの置き場所なのでstate内に計算式とかasyncとか書いたらだめです。あくまでも計算結果を保持する場所です。


getters:
・gettersオプションはstateの値を使用して計算をさせる式を書く場所です。
・stateの値を使用するだけなので、stateのデータの更新はgettersではやりません。
・gettersはコンポーネント内書くcomputedとほぼ同等ですが、gettersに書くことで計算式の共通化ができる。
・gettersで算出した値はキャッシュされ再評価はされない。ただ計算に使用しているstateの値が変更された場合は再評価されます。
・getters内の計算を行うときにgetters自身を引数には渡すこともできる。

 getters: {
　 //stateはstoreに定義してるstateを指してます。
  aaa: (state) => state.count + state.count
  bbb: (state, getters) => state.count + getters.aaa
 }
みたいにかけるよ。
・ここも計算した値を返す以外のことはしたらだめです。外部apiとかにアクセスとかはしたらだめです。計算を返すのみ。
・もちろんstateの値を取得して返すだけの処理を書いても良い。


mutations:
・mutationsオプションはstateを更新できる唯一の場所です。
・mutationsを実行できるのは基本的にactionsのみです。
・ミューテーション内で行う処理はすべて同期処理をしなければならない。非同期処理はミューテーションにも記述してはいけない。
・ミューテーションを呼び出すにはstore.commit('')をつかい、('')に呼び出す出したいミューテーションの名前を書く。
・ミューテーションを呼び出す際に第2引数payloadを渡せる。

 mutations: {
　 //stateはstoreに定義してるstateを指してます。
  increment(state) {
   state.count = state.count + 1
  }
 }
//これでstateの実行ができる。これはactions外で更新できる方法だが、基本的にactionsに記述する。
store.commit('increment')
【store.commitに第2引数を渡す方法】
//store.commit('increment', { amount: 5 })
・この第2引数のことをpayload（ペイロード）と呼ぶ

mutations: {
　//stateはstoreに定義してるstateを指してます。
 increment(state, payload) {
  state.count = state.count + payload.amount
 }
}
//ミューテーションを呼び出すときにペイロードを渡しミューテーション内で実行扱えるようにする。
store.commit('increment', { amount: 5 })


actions:
・actionsオプションは非同期処理や外部APIとの通信を行う役割です。
・ミューテーションを呼び出す役割も担っています。明確に言うとstore.commit()をactionsで記述することが多いということ。
・actionsはstore.dispatch('')を使用することによって実行できる。//store.dispatch('アクション名')
・actionには第1引数にstateではなく、contextという引数が渡されます。
・contextには【state/getters/dispatch/commit】がふくまれている。
・contextは分割代入という省略記法がつかえ、{ commit } と記述すると、var commit = context.commitと同じ事ができる。
・contextのなかでcommitのみしようする場合は、{ commit } と書いて良い。
・actionもミューテーションと同じく、第2引数にpayloadを渡せます。

 actions: {
  //アクションを呼び出すときはstore.dispatchをコンポーネントで記述して呼び出します。
  incrementAction(context) {
   context.commit('increment')
  }
 }
store.dispatch('incrementAction')

actions: {
 //分割代入をつかった書き方（contextのなかのcommitを分割代入した場合）
 incrementAction({ commit }) {
  commit('increment')
 }
}
store.dispatch('incrementAction')
```