# Instructions on how to setup context in a react application.

## In context/TestContextProvider.js

1. Create TestContextProvider.js in context directory with the following code:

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
            let response = await axios.get('/some_api', {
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
