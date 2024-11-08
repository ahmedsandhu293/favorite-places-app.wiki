| Class           | Property       |
|-----------------|----------------|
| `height1`       | height: 1      |
| `height1_2`     | height: 1.2    |
| `height1_3`     | height: 1.3    |
| `height1_4`     | height: 1.4    |
| `height1_5`     | height: 1.5    |
| `height2`       | height: 2      |
| `height3`       | height: 3      |
| `height4`       | height: 4      |
| `height5`       | height: 5      |
| `fullHeight`    | height: '100%' |
| `halfHeight`    | height: '50%'  |
| `fullHeight77`  | height: '77%'  |
| `quaterHeight`  | height: '30%'  |

---

## Example Usage

```javascript
import {View, Text} from 'react-native';
import { CSS } from '~/src/theme/styles';

const index = ()=>{
 return(
  <View style={[CSS.height5]}>
   <Text style={[CSS.colorPastelBlue]}>Hello World!</Text>
  </View>
)}