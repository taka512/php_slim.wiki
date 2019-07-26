# client code learning

client code is configured with react/typescript/babel/webpack

## react

tutorial is easy to understand about react  
https://reactjs.org/tutorial/tutorial.html

## react development environment

install latest version of node / npm in your local environment

**node/npm**  
https://qiita.com/tabolog/items/da18143e70f40e356b5d

babel is a tool to convert ESxx. webpack is a tool to combine the converted js.

**babel/webpack**  
https://ics.media/entry/16028

webpack-dev-server has to use when developing a server in the local environment

**webpack-dev-server**  
https://qiita.com/riversun/items/d27f6d3ab7aaa119deab

## redux

redux will be the library to replace the function of the state of react.   

**redux**  
https://redux.js.org/introduction/getting-started  
https://speakerdeck.com/jmblog/fen-wei-qi-deyatuteruren-xiang-kefalse-redux-zai-ru-men  

基本的な流れとしては「Actions -> Reducers -> Store」でStoreが状態（state）を持ち、Actionが発生した際に、Reducerを経由してStoreの状態（State）を更新する

### action

Actionとは、アクションの種別を表すtypeと、任意のパラメータを持ったアクション時に発生するデータの定義  
Action Creatorsは、アクションを作成する関数

```
ex)
/*
 * action types
 */

export const ADD_TODO = 'ADD_TODO'

/*
 * action creators
 */

export function addTodo(text) {
  return { type: ADD_TODO, text }
}
```

### reducer

「Reducer」は、Actionに呼応してアプリケーションの状態（state）をどのように変化させるか指定する役割を持った関数

役割

* アクションをハンドリング
* Stateを更新（引数のstateを更新せずに新しいstateオブジェクトを作成して更新)

```
ex)
function todoApp(state = initialState, action) {
  switch (action.type) {
    case ADD_TODO:
      return Object.assign({}, state, {
        todos: [
          ...state.todos,
          {
            text: action.text,
            completed: false
          }
        ]
      })
    default:
      return state
  }
}
```

Reducerでしてはいけないこと

* 引数が変更されるようなことはしてはいけません(Mutate its arguments;)
* API問い合わせやルーティングのような副作用を生み出す実装をしてはいけません(Perform side effects like API calls and routing transitions;)
* 純粋関数ではない関数を呼んではいけません（Math.random()やDate.Now()など）(Call non-pure functions, e.g. Date.now() or Math.random())

同じ引数を渡したら、常に同じ結果になるようにしなさいとの事

### store

* アプリケーションの状態（state）を保持します
* getState()メソッドを通して状態（state）へのアクセスを許可します
* dispatch(action)メソッドを通して状態（state）の更新を許可します
* subscribe(listener)メソッドを通してリスナーを登録します
* subscribe(listener)メソッドによって返された関数を通してリスナーの登録解除をハンドリングします

#### state

グローバルステート/ローカルステートという概念があり、子コンポーネントで閉じるようなステートはローカルステートと呼ぶ

### Presentational Components

データがどこから来たのか、どのように変更するのかを知らずレンダリングするだけのコンポーネント

* 「見た目」を実装
* 状態は持たない
* reduxに依存しない

### Stateless Functional Components

ステートレスコンポーネントとは以下のようにステートを保持しないコンポーネントで状態が無い場合、シンプルでおすすめ

```
<ul>
  {todos.map(todo =>
    <Todo
      completed=false
      onClick={() => toggleTodo(todo.id)}
    />
  )}
</ul>

const Todo = ({ onClick, completed}) => (
  <li
    onClick={onClick}
    style={{
      textDecoration: completed ? 'line-through' : 'none'
    }}
  >
  </li>
)
```

### Container Components

プレゼンテーションコンポーネントをReduxに接続するためのコンポーネント

* 「振る舞い」を実装
* 状態を持つ
* Reduxに依存する

## react-redux

reactとreduxの連携に必要

https://react-redux.js.org/introduction/quick-start

### connect

コンポーネントとreduxを紐づける、以下の記述をする事でコンポーネントのpropsにReduxの値が設定される

```
connect(
  mapStateToProps,    // コンポーネントに設定したい値をStateから設定
  mapDispatchToProps  // コンポーネントで利用したいアクションをDispatcherから設定
)(Component)
```

### mapStateToProps

connectしたコンポーネントにreduxのstateを紐づけるための設定を行います   
ストア状態全体からこのコンポーネントが必要とするデータを返すとコンポーネントのpropsにデータが渡されます。
この関数はconnectの最初の引数として渡されるべきで、Reduxストアの状態が変わるたびに呼び出されます。 設定したくない場合は、connectにnullまたはundefinedを渡します  
mapStateToProps関数の最初の引数は、Reduxストア全体の状態（store.getState（）の呼び出しによって返される値と同じ）

```
const mapStateToProps = (state, ownProps) => ({
})
```

### mapDispatchToProps

connectしたコンポーネントにアクションへのdispatchを紐づける設定を行います
例だとコンポーネントのpropにhandleClickというコールバックが設定されます。コールバックを実行するとincrementアクションをdispatchします

```
function mapDispatchToProps(dispatch) {
  return {
    handleClick: () => { dispatch(increment()) }
  }
}
```

## Redux-Thunk

非同期通信を行うライブラリ、ActionCreatorが関数を返すと非同期実行してくれる

## typescriptについて学ぶ

typescriptはjavascriptに型を導入して、コードの品質を向上させます。

https://www.typescriptlang.org/docs/handbook/react-&-webpack.html

https://github.com/piotrwitek/react-redux-typescript-guide

## linter&formatter

eslintとprettierを使用している
eslintとprettierを別々に実行するのではなく、eslintでprettierのチェックしてる

## test

### jestについて学ぶ

testはjestを使います。

https://jestjs.io/ja/

スナップショットテストはlintの除外とか個別ファイルのスナップショット更新など検討が必要なので未使用

https://jestjs.io/docs/ja/snapshot-testing.html

### enzyme

https://airbnb.io/enzyme/

### jest-enzyme matcher

https://www.npmjs.com/package/jest-enzyme
