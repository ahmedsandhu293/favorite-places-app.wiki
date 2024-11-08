## Text Alignment 

| Class         | React Native Property   | Value            |
|---------------|--------------------------|------------------|
| `textCenter`  | `textAlign`             | `center`         |
| `textJustify` | `textAlign`             | `justify`        |
| `textLeft`    | `textAlign`             | `left`           |
| `textRight`   | `textAlign`             | `right`          |

---

## Example Usage

```javascript
import {View, Text} from 'react-native';
import { CSS } from '~/src/theme/styles';

const index = ()=>{
 return(
  <View>
   <Text style={[CSS.textCenter]}>Hello World!</Text>
  </View>
)}