## Border Widths

| Class               | Border Width                    |
|---------------------|----------------------------------|
| `borderW1`          | borderWidth: 1                   |
| `borderTopW1`       | borderTopWidth: 1                |
| `borderBottomW1`    | borderBottomWidth: 1, borderLeftWidth: 0, borderTopWidth: 0, borderRightWidth: 0 |

---

## Example Usage

```javascript
import {Pressable, Text} from 'react-native';
import { CSS } from '~/src/theme/styles';

const index = ()=>{
 return(
  <Pressable style={[CSS.goldenBorder, CSS.borderW1]}>
   <Text>Hello World!</Text>
  </Pressable>
)}
