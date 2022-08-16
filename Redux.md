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