# How to set up Redux in a React application

## 1. Install packages

```
npm i redux react-redux redux-thunk redux-logger @reduxjs/toolkit
```

## 2. Create redux directory under src

## 3. Create store.js file inside redux directory (/src/redux/store.js)

## 4. Inside store.js initialize redux configurations. See below:

_/redux/store.js_
```
import { compose, legacy_createStore as createStore, applyMiddleware } from 'redux';
import { logger } from 'redux-logger';
import { rootReducer } from './root-reducer';
import thunk from 'redux-thunk';

const middleWares = [logger, thunk];
const composedEnhancers = compose(applyMiddleware(...middleWares));

export const store = createStore(rootReducer, undefined, composedEnhancers);
```

## 5. Inside index.js, wrap App with Provider from redux. See below:

_/src/index.js_
```
import React from 'react';
import ReactDOM from 'react-dom';
import './sass/index.scss';
import App from './App';
import reportWebVitals from './reportWebVitals';

import { Provider } from 'react-redux';
import { store } from './redux/store'

const rootElement = document.getElementById("root");
ReactDOM.render(
  <React.StrictMode>
    <Provider store={store}>
      <App />
    </Provider>
  </React.StrictMode>,
  rootElement
);

// If you want to start measuring performance in your app, pass a function
// to log results (for example: reportWebVitals(console.log))
// or send to an analytics endpoint. Learn more: https://bit.ly/CRA-vitals
reportWebVitals();
```