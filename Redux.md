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

## 6. Create utils directory under redux directory and create reducer.utils.js file with the following code within:

_/redux/utils/reducer.utils.js_
```
export const createAction = (type, payload) => ({ type, payload });
```

* This reusable util creates actions for the reducer

## 7. Create directory for whatever reducers your application needs (ex. item) and create the following files within the directory:

* This setup integrates redux-thunk for async functions

1. item.actions.js

```
import { ITEM_ACTION_TYPES } from "./item.types";
import { createAction } from "../utils/reducer.utils";
import axios from "axios";

export const fetchItemsStart = () => createAction(ITEM_ACTION_TYPES.FETCH_ITEM_START);

export const fetchItemsSuccess = (items) => createAction(ITEM_ACTION_TYPES.FETCH_ITEM_SUCCESS, items);

export const fetchItemsFailed = (error) => createAction(ITEM_ACTION_TYPES.FETCH_ITEM_FAILED, error);

// thunk function
// pass token in as parameter for token based authenticated api calls
export const fetchItemsAsync = (token) => async (dispatch) => {
    dispatch(fetchItemsStart());
    try {
        const { data } = await axios.get('/ITEM_API_URL', {
            headers: {
                'Authorization': 'Bearer ' + token
            }
        });
        dispatch(fetchRolesSuccess(data));
    } catch (error) {
        dispatch(fetchRolesFailed(error));
    }
}
```

2. item.reducer.js

```
import { ITEM_ACTION_TYPES } from "./item.types";

const INITIAL_STATE = {
    items: [],
    isLoading: false,
    error: null,
}

export const itemReducer = (state = INITIAL_STATE, action = {}) => {
    const { type, payload } = action;

    switch(type) {
        case ITEM_ACTION_TYPES.FETCH_ITEMS_START:
            return { ...state, isLoading: true }

        case ITEM_ACTION_TYPES.FETCH_ITEMS_SUCCESS:
            return { ...state, roles: payload, isLoading: false };

        case ITEM_ACTION_TYPES.FETCH_ITEMS_FAILED:
            return { ...state, error: payload, isLoading: false };

        default:
            return state;
    }
}
```

3. item.selectors.js

```
export const selectItems = (state) => state.item.items;

export const selectIsLoadingItems = (state) => state.item.isLoading;

export const selectFetchErrorItems = (state) => state.item.error;
```

4. item.types.js

```
export const ITEM_ACTION_TYPES = {
    FETCH_ITEMS_START: 'FETCH_ITEMS_START',
    FETCH_ITEMS_SUCCESS: 'FETCH_ITEMS_SUCCESS',
    FETCH_ITEMS_FAILED: 'FETCH_ITEMS_FAILED',
}
```

## 8. Create root-reducer.js under redux directory with the following:

_/redux/root-reducer.js_
```
import { combineReducers } from "redux";
import { itemReducer } from "./item/item.reducer";

export const rootReducer = combineReducers({
    item: itemReducer,
})
```

## 9. Set up in redux complete at this point. To use the state in redux store, go to component that needs access to the state and set it up like the following:

_Items.js_
```
import axios from 'axios'
import React, { useContext, useEffect } from 'react'
import UserContext from '../context/user/UserContextProvider'
import { useSelector, useDispatch } from 'react-redux'
import { fetchItemsAsync } from '../redux/item/item.actions'
import { selectItems, selectIsLoadingItems, selectFetchErrorItems } from '../redux/item/item.selectors'

const Items = () => {

    const dispatch = useDispatch();
    const items = useSelector(selectItems);
    const isLoading = useSelector(selectIsLoadingItems);
    const fetchError = useSelector(selectFetchErrorItems);

    const { token } = useContext(UserContext)

    useEffect(() => {
        dispatch(fetchItemsAsync(token));
    }, [token])

    return (
        <div>
            <h1>Items</h1>
            { isLoading && <p>Loading items...</p> }
            { fetchError && <p style={{ color: 'red' }}>There was an error fetching items data: "{fetchError.toString()}"</p> }
            { !isLoading && !fetchError &&
                items.length ?
                    items.map(item => (
                        <p>{item.name}</p>
                    ))
                    : <p>No items to display.</p>
            }
        </div>
    )
}

export default Items;
```