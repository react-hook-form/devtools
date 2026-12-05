# React Hook Form DevTools

Performant, flexible and extensible forms with easy-to-use validation.

## 🚀 DevTools has a new home!

Starting from React Hook Form **v7.93.0**, DevTools is built directly into `react-hook-form`.

No additional package is required. The new DevTools is lightweight and available through a separate entry point, keeping your core bundle unaffected when unused.

## Installation

```bash
npm install react-hook-form@latest
```

## Quickstart

```tsx
import { useForm } from 'react-hook-form';
import { DevTool } from 'react-hook-form/devtools';

function App() {
  const { register, control, handleSubmit } = useForm();

  return (
    <>
      <form onSubmit={handleSubmit(console.log)}>
        <input {...register('firstName')} />
        <input type="submit" />
      </form>

      <DevTool control={control} placement="top-left" />
    </>
  );
}

export default App;
```

## Migration

Replace your existing import:

```diff
- import { DevTool } from '@hookform/devtools';
+ import { DevTool } from 'react-hook-form/devtools';
```

You can then remove the standalone package:

```bash
npm uninstall @hookform/devtools
```

The standalone `@hookform/devtools` package remains available for existing applications. New development will continue in the main React Hook Form repository.

## Links

- [React Hook Form](https://github.com/react-hook-form/react-hook-form)
- [DevTools source code](https://github.com/react-hook-form/react-hook-form/tree/master/src/devtools)
- [Official website](https://react-hook-form.com)

## ❤️ Thank You

A huge thank you to all the contributors, sponsors and community members who have supported React Hook Form DevTools over the years!
