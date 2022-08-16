# Instructions on how to setup context in a react application

## 1. src/context/TestContextProvider.js

* Create TestContextProvider.js in context directory with the following code:

```
import React, { createContext, useContext, useState } from 'react';
import axios from 'axios';

export const useTestContext = () => useContext(TestContext)

const TestContext = createContext({});

export const TestContextProvider = ({ children }) => {

    const [testState, setTestState] = useState(false);
    const [items, setItems] = useState([]);

    const toggleTestState = () => {
        setTestState1(!testState)
    };
    
    const getItems = async () => {
        try {
            let response = await axios.get('/some_api_url', {
                headers: {
                    'Authorization': 'Bearer ' + token
                }
            });
            setItems(response.data);
        } catch (error) {
            console.log(error);
        }
    }

    return (
        <TestContext.Provider value={{
            testState, setTestState, items, setItems, toggleTestState, getItems
        }}>
            {children}
        </TestContext.Provider>
    )
}

export default TestContext;
```

* Can store state and functions in context and pass them in as values to the context provider for child components to consume in the application.
* For the getItems async function, pass headers as a secondary parameter for api requests requiring token authentication.

## 2. /src/index.js

* Import TestContextProvider in index.js and wrap it around <App /> so any component within the App component can have access to the state and functions in the TestContextProvider. See code below:

```
import React from 'react';
import ReactDOM from 'react-dom';
import { BrowserRouter } from 'react-router-dom';
import './index.scss';
import App from './App';
import reportWebVitals from './reportWebVitals';
import { TestContextProvider } from './contexts/TestContextProvider';

ReactDOM.render(
  <React.StrictMode>
    <BrowserRouter>
      <TestContextProvider>
        <App />
      </TestContextProvider>
    </BrowserRouter>
  </React.StrictMode>,
  document.getElementById('root')
);

// If you want to start measuring performance in your app, pass a function
// to log results (for example: reportWebVitals(console.log))
// or send to an analytics endpoint. Learn more: https://bit.ly/CRA-vitals
reportWebVitals();
```

## 3. Any component you wish to use context values in (ex. Shop.js)

* Import useContext hook and TestContext. Pass in TestContext into useContext hook. See code below:

```
import React, { useContext, useEffect } from 'react';
import TestContext from './context/TestContextProvider'

const Shop = () => {

  const { items, getItems } = useContext(TestContext);

  useEffect(() => {
    getItems();
  }, [])

  return (
    <h1>Item Page</h1>
    { items.length ? 
      items.map(item => (
       <p>{item}</p>
      ))
      : <p>No items to display.</p>
    }
  )
}

export default Shop;
```

* Shows use of state (items) and function (getItems)