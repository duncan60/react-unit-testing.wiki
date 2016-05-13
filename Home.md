這篇把焦點放到 react unit testing 上，來做一些實際的測試範例。

學習過程建立兩個 github Repositories : 
- [redux-unit-testing](https://github.com/duncan60/redux-unit-testing)：著重在 redux 的測試
- [react-unit-testing](https://github.com/duncan60/react-unit-testing)：著重在 react 的測試

關於基礎，可以透過下面文章學習：

*  [测试框架 Mocha 实例教程](http://www.ruanyifeng.com/blog/2015/12/a-mocha-tutorial-of-examples.html)
*  [React 测试入门教程](http://www.ruanyifeng.com/blog/2016/02/react-testing-tutorial.html)
*  [Babel 入门教程](http://www.ruanyifeng.com/blog/2016/01/babel.html)

## 環境建置

----------
開始前一樣先來認識測試環境：

package.json
```js
"devDependencies": {
    "babel-core": "^6.5.2",
    "babel-loader": "^6.2.2",
    "babel-preset-es2015": "^6.5.0",
    "babel-preset-react": "^6.5.0",
    "babel-preset-react-hmre": "^1.1.0",
    "babel-preset-stage-0": "^6.5.0",
    "chai": "^3.5.0",
    "enzyme": "^2.0.0",
    "express": "^4.13.4",
    "jsdom": "^3.1.2",
    "mocha": "^2.4.5",
    "mocha-loader": "^0.7.1",
    "parallelshell": "^2.0.0",
    "react-addons": "^0.9.1-deprecated",
    "react-addons-test-utils": "^0.14.7",
    "react-transform-hmr": "^1.0.2",
    "webpack": "^1.12.13",
    "webpack-dev-middleware": "^1.5.1",
    "webpack-dev-server": "^1.14.1",
    "webpack-hot-middleware": "^2.7.1"
  },
  "dependencies": {
    "react": "^0.14.7",
    "react-dom": "^0.14.7"
  }
```
環境增加了針對 react dom 做測試的 packages，除了 react 跟 webpack 開發所需要的外，主要協助測試的是：

* [react-addons-test-utils](https://facebook.github.io/react/docs/test-utils.html) : 官方提供專為測試的 library，
* [enzyme](https://github.com/airbnb/enzyme): 封裝官方的第三方 library，使用起來會更直觀方便
* [jsdom](https://github.com/tmpvar/jsdom): 模擬測試時 DOM 需要的環境，建立 global 的 document, window, navigator 變數
 
## npm script

----------

package.json
```js
"scripts": {
    "test": "mocha --compilers js:babel-core/register --require ./test/test_helper.js",
    "test:watch": "npm run test -- --watch",
    "server": "node server.js",
    "dev-test-on-terminal": "parallelshell 'npm run test:watch' 'npm run server'",
    "test-on-browser": "webpack-dev-server --port 3001 --hot --colors --config webpack.test.config.js",
    "dev-test-on-browser": "parallelshell 'npm run test-on-browser' 'npm run server'"
  }
```
運行 terminal 執行測試時，指定了一個 .js，測試前執行，透過 jsdom 建立 DOM 需要的環境：

test/test_helper.js

```js
import jsdom from 'jsdom';

if (typeof document === 'undefined') {
    global.document = jsdom.jsdom('<!doctype html><html><body></body></html>');
    global.window = document.defaultView;
    global.navigator = global.window.navigator;
}
```
[parallelshell](https://github.com/keithamus/parallelshell) 方便一塊執行 npm script，開發的同時順便執行 testing 。

## Write test case

----------

使用官方的 react-addons-test-utils 寫 component 測試，有兩種方式：shallow rendering 及 renderIntoDocument testing。各有自己的優缺點，可以看測試需求決定要使用什麼方式。
shallow rendering 是以虛擬 DOM 來驗證測試結果，優點是處理處度快，如果要以真實 DOM 及模擬 handler 反應， renderIntoDocument testing 就很適合。

#### react-addons-test-utils
shallow rendering：

test/components/voting_spec.js

```js
  it('renders a pair of buttons', () =>{
      const renderer = createRenderer();
      renderer.render(<Voting pair={["Trainspotting", "28 Days Later"]} />);
      const component = renderer.getRenderOutput();
      const childrenPair = component.props.children.props.pair;
      expect(childrenPair.length).to.equal(2);
      expect(childrenPair).to.deep.equal(["Trainspotting", "28 Days Later"]);
  });
```

renderIntoDocument testing：

test/components/voting_spec.js

```js
  it('renders a pair of buttons', () =>{
      const component = renderIntoDocument(
          <Voting pair={["Trainspotting", "28 Days Later"]} />
      );
      const buttons = scryRenderedDOMComponentsWithTag(component, 'button');
      expect(buttons.length).to.equal(2);
      expect(findDOMNode(buttons[0]).textContent).to.equal('Trainspotting');
      expect(findDOMNode(buttons[1]).textContent).to.equal('28 Days Later');
  });
```

renderIntoDocument testing handler：

test/components/voting_spec.js

```js
  it('invokes callback when a button is clicked', () => {
      let votedWith;
      const vote = (entry) => votedWith = entry;
      const component = renderIntoDocument(
          <Voting
              pair={["Trainspotting", "28 Days Later"]}
              vote={vote}/>
      );
      const buttons = scryRenderedDOMComponentsWithTag(component, 'button');
      Simulate.click(findDOMNode(buttons[0]));
      expect(votedWith).to.equal('Trainspotting');
  });
```
#### enzyme
不喜歡官方提供的寫法， 透過 enzyme 包裝寫法就類似 jQuery 的方式讓我們較習慣，能做的功能就是跟官方的一樣：

enzyme render testing：

test/components/voting_spec.enzyme.js

```js
  it('renders a pair of buttons', () =>{
      const component = mount(
          <Voting pair={["Trainspotting", "28 Days Later"]} />
      );
      const buttons = component.find('button');
      expect(buttons.length).to.equal(2);

      expect(component.find('button').at(0).text()).to.equal('Trainspotting');
      expect(component.find('button').at(1).text()).to.equal('28 Days Later');
  });
```

enzyme render testing handler：

test/components/voting_spec.enzyme.js

```js
  it('invokes callback when a button is clicked', () => {
      let votedWith;
      const vote = (entry) => votedWith = entry;
      const component = mount(
          <Voting winner="Trainspotting" />
      );
      const buttons = component.find('button');
      buttons[0].simulate('click');
      expect(votedWith).to.equal('Trainspotting');
  });
```

## 結論

----------
雖然還沒有在專案上執行過 react components tesing， 但想像起來執行前先設定好測試的目標， 因位實際開發組合起來的介面(page, container, widget)複雜度千奇百怪變化度也很高，也就不適合拿來做 testing， 縮小在最小元件去做 testing ，會是比較好的方式。最後，還是希望之後真的能堅持住先測試後開發。

