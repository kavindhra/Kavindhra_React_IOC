# React Counter App

A beginner React project with three buttons:
- **Increase** adds 1 to the count.
- **Decrease** subtracts 1 from the count.
- **Reset** sets the count back to 0.

## Requirements
- Node.js (LTS version)
- VS Code

## Run the project
1. Extract the ZIP file.
2. Open the `react-counter-app` folder in VS Code.
3. Open the VS Code terminal.
4. Install dependencies:

```bash
npm install
```

5. Start the app:

```bash
npm run dev
```

6. Open the local URL shown in the terminal (usually `http://localhost:5173`).

## Main concept: useState

```jsx
const [count, setCount] = useState(0);
```

- `count` stores the current number.
- `setCount` updates the number.
- `useState(0)` sets the starting value to zero.

The `onClick` event runs a function when a button is clicked. React updates the displayed count whenever the state changes.
