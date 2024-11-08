| Class             | Z-Index Property |
|-------------------|------------------|
| `negativeZindex`  | zIndex: -1       |
| `positiveZindex`  | zIndex: 1        |

---

## Example Usage

```javascript
import {View, Text} from 'react-native';
import { CSS } from '~/src/theme/styles';

const index = ()=>{
 return(
  <View style={[CSS.positiveZindex]}>
   <Text style={[CSS.colorPastelBlue]}>Hello World!</Text>
  </View>
)}
