# ProductCard React Component Example

This project demonstrates a simple `ProductCard` React component that displays product information using props. The component is reusable and can be rendered dynamically with different product data.

## Features

- **Reusable Card Component**: Displays product name, price, and stock status.
- **Dynamic Rendering**: Easily render multiple products by passing different props.
- **Simple Styling**: Clean and minimal card layout using inline styles.

## Usage

1. **ProductCard Component**

````jsx
import React from 'react';

function ProductCard({ name, price, inStock }) {
  return (
    <div style={{
      border: '1px solid #ccc',
      borderRadius: '8px',
      padding: '16px',
      margin: '8px',
      width: '220px',
      boxShadow: '0 2px 8px #eee'
    }}>
      <h2>{name}</h2>
      <p>Price: <strong>${price}</strong></p>
      <p>Status: {inStock ? <span style={{color: 'green'}}>In Stock</span> : <span style={{color: 'red'}}>Out of Stock</span>}</p>
    </div>
  );
}

export default ProductCard;
````

# React + Vite

This template provides a minimal setup to get React working in Vite with HMR and some ESLint rules.

Currently, two official plugins are available:

- [@vitejs/plugin-react](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react) uses [Babel](https://babeljs.io/) for Fast Refresh
- [@vitejs/plugin-react-swc](https://github.com/vitejs/vite-plugin-react/blob/main/packages/plugin-react-swc) uses [SWC](https://swc.rs/) for Fast Refresh

## Expanding the ESLint configuration

If you are developing a production application, we recommend using TypeScript with type-aware lint rules enabled. Check out the [TS template](https://github.com/vitejs/vite/tree/main/packages/create-vite/template-react-ts) for information on how to integrate TypeScript and [`typescript-eslint`](https://typescript-eslint.io) in your project.
