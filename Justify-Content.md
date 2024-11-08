| Class                  | Properties                          |
|------------------------|------------------------------------|
| `center`               | `alignItems: 'center'`, `justifyContent: 'center'` |
| `justifyContentCenter` | `justifyContent: 'center'`         |
| `justifyContentEvenly` | `justifyContent: 'space-evenly'`   |
| `justifyContentAround` | `justifyContent: 'space-around'`   |
| `justifyContentBetween`| `justifyContent: 'space-between'`  |
| `justifyContentEnd`    | `justifyContent: 'flex-end'`       |
| `justifyContentStart`  | `justifyContent: 'flex-start'`     |


---

## Example Usage

```javascript
import {View, Text} from 'react-native';
import { CSS } from '~/src/theme/styles';

const index = ()=>{
 return(
  <View style={[CSS.row, CSS.justifyContentBetween, CSS.fullWidth]}>
   <Text style={[CSS.colorPastelBlue]}>Hello</Text>
   <Text style={[CSS.colorBlack]}>World!</Text>
  </View>
)}
