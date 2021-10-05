# Welcome to the E-Commerce-PF10 wiki!


## useLocalStorage
Hook creado para mantener estado de los input en dicha app utilizando windows.localstorage.
**Implementacion: **
_// Se llama al hook_
import {useLocalStorage} from '../Hooks/useLocalStorage';

_// Al momento de utilizar useState, este se reemplaza por dicho hook. el cual recibe un key(ej:'text') y un initialValue(ej:'')_
const [input, setInput] = useLocalStorage('text', '');