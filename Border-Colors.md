| Class                    | Border Color                    |
|--------------------------|----------------------------------|
| `blueBorder`             | borderColor: Colors.blue         |
| `pastelBlueBorder`       | borderColor: Colors.pastelblue   |
| `lightGrayBlackBorder`   | borderColor: Colors.lightGrayBlackBorder |
| `goldenBorder`           | borderColor: Colors.goldenBorder |
| `errorBorder`            | borderColor: Colors.error        |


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