# Importing bibtex from the public folder

### Prequisites

The public folder has to be defined through the `vite-config.ts`. To do this, define `publicDir. E.g. 

```typescript
export default defineConfig({
    plugins: [react()],
    publicDir: "demo-public", // setting the public folder
});
```
### Using the Citation component in a React function. 

Create the hook for state management. 

```typescript
const [bibtex, setTexts] = useState<string[]>([]);
```
Create the use effect. This is to ensure that the references will be loaded on mounting (usually loading or re-loading) the page. 

```typescript
useEffect(() => {
        importBibFileAsync("example.bib") // loading the file "examlple.bib" from the public folder
            .then(setTextsB) // setting the bibtex sources to the contents of the file 
            .catch(console.error);
    }, []);
```
Use the loaded bibtex references for the Citation component. Here an example in the Vancouver Citation style. 

```html
<h3>References</h3>
<Citations bibtexSources={bibtex} style="vancouver"/>
```

### Minimal full example

```typescript
import {importBibFileAsync, Citations} from "@liliana-sanfilippo/react-bibtex-reference-generator";
import {useEffect, useState} from "react";

export default function App() {
    const [bibtex, setTexts] = useState<string[]>([]);
    useEffect(() => {
        importBibFileAsync("example.bib") // loading the file "examlple.bib" from the public folder
            .then(setTextsB) // setting the bibtex sources to the contents of the file 
            .catch(console.error);
    }, []);

    return (
        <div>
            <h3>References</h3>
            <Citations bibtexSources={bibtex} style="vancouver"/>
        </div>
    )
}

```