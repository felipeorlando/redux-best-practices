# Complete Slice Patterns

## Table of Contents
- [Normalized Entity Slice](#normalized-entity-slice)
- [Async Slice with Loading States](#async-slice-with-loading-states)
- [Complete Feature Example](#complete-feature-example)

## Normalized Entity Slice

```typescript
// features/products/productsSlice.ts
import {
  createSlice,
  createAsyncThunk,
  createEntityAdapter,
  PayloadAction
} from '@reduxjs/toolkit'
import type { RootState } from '../../app/store'

interface Product {
  id: string
  name: string
  price: number
  categoryId: string
}

// Entity adapter handles normalization automatically
const productsAdapter = createEntityAdapter<Product>({
  selectId: (product) => product.id,
  sortComparer: (a, b) => a.name.localeCompare(b.name)
})

interface ProductsState {
  status: 'idle' | 'loading' | 'succeeded' | 'failed'
  error: string | null
}

const initialState = productsAdapter.getInitialState<ProductsState>({
  status: 'idle',
  error: null
})

export const fetchProducts = createAsyncThunk(
  'products/fetchProducts',
  async (_, { rejectWithValue }) => {
    try {
      const response = await fetch('/api/products')
      if (!response.ok) throw new Error('Failed to fetch')
      return (await response.json()) as Product[]
    } catch (err) {
      return rejectWithValue((err as Error).message)
    }
  }
)

const productsSlice = createSlice({
  name: 'products',
  initialState,
  reducers: {
    productAdded: productsAdapter.addOne,
    productUpdated: productsAdapter.updateOne,
    productRemoved: productsAdapter.removeOne,
    productsCleared: productsAdapter.removeAll
  },
  extraReducers: (builder) => {
    builder
      .addCase(fetchProducts.pending, (state) => {
        state.status = 'loading'
        state.error = null
      })
      .addCase(fetchProducts.fulfilled, (state, action) => {
        state.status = 'succeeded'
        productsAdapter.setAll(state, action.payload)
      })
      .addCase(fetchProducts.rejected, (state, action) => {
        state.status = 'failed'
        state.error = action.payload as string
      })
  }
})

export const { productAdded, productUpdated, productRemoved, productsCleared } =
  productsSlice.actions

// Selectors - adapter provides these automatically
export const {
  selectAll: selectAllProducts,
  selectById: selectProductById,
  selectIds: selectProductIds
} = productsAdapter.getSelectors((state: RootState) => state.products)

// Custom selectors
export const selectProductsStatus = (state: RootState) => state.products.status
export const selectProductsError = (state: RootState) => state.products.error

export default productsSlice.reducer
```

## Async Slice with Loading States

```typescript
// features/auth/authSlice.ts
import { createSlice, createAsyncThunk, PayloadAction } from '@reduxjs/toolkit'
import type { RootState } from '../../app/store'

interface User {
  id: string
  email: string
  name: string
}

interface AuthState {
  user: User | null
  token: string | null
  status: 'idle' | 'loading' | 'succeeded' | 'failed'
  error: string | null
}

const initialState: AuthState = {
  user: null,
  token: null,
  status: 'idle',
  error: null
}

export const login = createAsyncThunk(
  'auth/login',
  async (credentials: { email: string; password: string }, { rejectWithValue }) => {
    try {
      const response = await fetch('/api/auth/login', {
        method: 'POST',
        headers: { 'Content-Type': 'application/json' },
        body: JSON.stringify(credentials)
      })
      if (!response.ok) {
        const error = await response.json()
        return rejectWithValue(error.message)
      }
      return await response.json()
    } catch (err) {
      return rejectWithValue('Network error')
    }
  }
)

export const logout = createAsyncThunk('auth/logout', async () => {
  await fetch('/api/auth/logout', { method: 'POST' })
})

const authSlice = createSlice({
  name: 'auth',
  initialState,
  reducers: {
    // Synchronous actions
    tokenRefreshed: (state, action: PayloadAction<string>) => {
      state.token = action.payload
    },
    credentialsCleared: (state) => {
      state.user = null
      state.token = null
      state.status = 'idle'
    }
  },
  extraReducers: (builder) => {
    builder
      // Login
      .addCase(login.pending, (state) => {
        state.status = 'loading'
        state.error = null
      })
      .addCase(login.fulfilled, (state, action) => {
        state.status = 'succeeded'
        state.user = action.payload.user
        state.token = action.payload.token
      })
      .addCase(login.rejected, (state, action) => {
        state.status = 'failed'
        state.error = action.payload as string
      })
      // Logout
      .addCase(logout.fulfilled, (state) => {
        state.user = null
        state.token = null
        state.status = 'idle'
      })
  }
})

export const { tokenRefreshed, credentialsCleared } = authSlice.actions

// Selectors
export const selectCurrentUser = (state: RootState) => state.auth.user
export const selectIsAuthenticated = (state: RootState) => !!state.auth.token
export const selectAuthStatus = (state: RootState) => state.auth.status
export const selectAuthError = (state: RootState) => state.auth.error

export default authSlice.reducer
```

## Complete Feature Example

### File Structure
```
src/features/todos/
├── todosSlice.ts
├── todosSelectors.ts
├── todosAPI.ts
└── components/
    ├── TodoList.tsx
    └── TodoItem.tsx
```

### todosAPI.ts
```typescript
const BASE_URL = '/api/todos'

export interface Todo {
  id: string
  text: string
  completed: boolean
  userId: string
}

export const todosAPI = {
  fetchAll: async (): Promise<Todo[]> => {
    const response = await fetch(BASE_URL)
    if (!response.ok) throw new Error('Failed to fetch todos')
    return response.json()
  },

  create: async (text: string): Promise<Todo> => {
    const response = await fetch(BASE_URL, {
      method: 'POST',
      headers: { 'Content-Type': 'application/json' },
      body: JSON.stringify({ text })
    })
    if (!response.ok) throw new Error('Failed to create todo')
    return response.json()
  },

  toggle: async (id: string): Promise<Todo> => {
    const response = await fetch(`${BASE_URL}/${id}/toggle`, { method: 'PATCH' })
    if (!response.ok) throw new Error('Failed to toggle todo')
    return response.json()
  },

  delete: async (id: string): Promise<void> => {
    const response = await fetch(`${BASE_URL}/${id}`, { method: 'DELETE' })
    if (!response.ok) throw new Error('Failed to delete todo')
  }
}
```

### todosSlice.ts
```typescript
import { createSlice, createAsyncThunk, createEntityAdapter } from '@reduxjs/toolkit'
import { todosAPI, Todo } from './todosAPI'
import type { RootState } from '../../app/store'

const todosAdapter = createEntityAdapter<Todo>()

interface TodosState {
  status: 'idle' | 'loading' | 'succeeded' | 'failed'
  error: string | null
  filter: 'all' | 'active' | 'completed'
}

const initialState = todosAdapter.getInitialState<TodosState>({
  status: 'idle',
  error: null,
  filter: 'all'
})

// Thunks
export const fetchTodos = createAsyncThunk('todos/fetchTodos', todosAPI.fetchAll)
export const addTodo = createAsyncThunk('todos/addTodo', todosAPI.create)
export const toggleTodo = createAsyncThunk('todos/toggleTodo', todosAPI.toggle)
export const deleteTodo = createAsyncThunk('todos/deleteTodo', todosAPI.delete)

const todosSlice = createSlice({
  name: 'todos',
  initialState,
  reducers: {
    filterChanged: (state, action) => {
      state.filter = action.payload
    }
  },
  extraReducers: (builder) => {
    builder
      .addCase(fetchTodos.pending, (state) => { state.status = 'loading' })
      .addCase(fetchTodos.fulfilled, (state, action) => {
        state.status = 'succeeded'
        todosAdapter.setAll(state, action.payload)
      })
      .addCase(fetchTodos.rejected, (state, action) => {
        state.status = 'failed'
        state.error = action.error.message ?? 'Failed'
      })
      .addCase(addTodo.fulfilled, todosAdapter.addOne)
      .addCase(toggleTodo.fulfilled, (state, action) => {
        todosAdapter.updateOne(state, {
          id: action.payload.id,
          changes: { completed: action.payload.completed }
        })
      })
      .addCase(deleteTodo.fulfilled, (state, action) => {
        todosAdapter.removeOne(state, action.meta.arg)
      })
  }
})

export const { filterChanged } = todosSlice.actions
export default todosSlice.reducer
```

### todosSelectors.ts
```typescript
import { createSelector } from '@reduxjs/toolkit'
import type { RootState } from '../../app/store'

const todosAdapter = createEntityAdapter()
const todosSelectors = todosAdapter.getSelectors((state: RootState) => state.todos)

export const selectAllTodos = todosSelectors.selectAll
export const selectTodoById = todosSelectors.selectById
export const selectTodoIds = todosSelectors.selectIds

export const selectTodosStatus = (state: RootState) => state.todos.status
export const selectTodosFilter = (state: RootState) => state.todos.filter

export const selectFilteredTodos = createSelector(
  [selectAllTodos, selectTodosFilter],
  (todos, filter) => {
    switch (filter) {
      case 'active': return todos.filter(t => !t.completed)
      case 'completed': return todos.filter(t => t.completed)
      default: return todos
    }
  }
)

export const selectTodoStats = createSelector(
  [selectAllTodos],
  (todos) => ({
    total: todos.length,
    completed: todos.filter(t => t.completed).length,
    active: todos.filter(t => !t.completed).length
  })
)
```

### TodoList.tsx
```typescript
import { useEffect } from 'react'
import { useAppSelector, useAppDispatch } from '../../app/hooks'
import { fetchTodos } from './todosSlice'
import { selectFilteredTodos, selectTodosStatus } from './todosSelectors'
import { TodoItem } from './TodoItem'

export const TodoList = () => {
  const dispatch = useAppDispatch()
  const todos = useAppSelector(selectFilteredTodos)
  const status = useAppSelector(selectTodosStatus)

  useEffect(() => {
    if (status === 'idle') {
      dispatch(fetchTodos())
    }
  }, [status, dispatch])

  if (status === 'loading') return <div>Loading...</div>
  if (status === 'failed') return <div>Error loading todos</div>

  return (
    <ul>
      {todos.map(todo => (
        <TodoItem key={todo.id} todoId={todo.id} />
      ))}
    </ul>
  )
}
```

### TodoItem.tsx
```typescript
import { useAppSelector, useAppDispatch } from '../../app/hooks'
import { toggleTodo, deleteTodo } from './todosSlice'
import { selectTodoById } from './todosSelectors'

interface Props {
  todoId: string
}

export const TodoItem = ({ todoId }: Props) => {
  const dispatch = useAppDispatch()
  const todo = useAppSelector(state => selectTodoById(state, todoId))

  if (!todo) return null

  return (
    <li>
      <input
        type="checkbox"
        checked={todo.completed}
        onChange={() => dispatch(toggleTodo(todoId))}
      />
      <span style={{ textDecoration: todo.completed ? 'line-through' : 'none' }}>
        {todo.text}
      </span>
      <button onClick={() => dispatch(deleteTodo(todoId))}>Delete</button>
    </li>
  )
}
```
