## Column Layouts

| Class          | Properties                           |
|----------------|-------------------------------------|
| `column`       | `flexDirection: 'column'`           |
| `columnReverse`| `flexDirection: 'column-reverse'`   |
| `colCenter`    | `flexDirection: 'column'`, `alignItems: 'center'`, `justifyContent: 'center'` |
| `colVCenter`   | `flexDirection: 'column'`, `alignItems: 'center'` |
| `colHCenter`   | `flexDirection: 'column'`, `justifyContent: 'center'` |

## Row Layouts

| Class          | Properties                           |
|----------------|-------------------------------------|
| `row`          | `flexDirection: 'row'`              |
| `rowReverse`   | `flexDirection: 'row-reverse'`      |
| `rowCenter`    | `flexDirection: 'row'`, `alignItems: 'center'`, `justifyContent: 'center'` |
| `rowVCenter`   | `flexDirection: 'row'`, `justifyContent: 'center'` |
| `rowHCenter`   | `flexDirection: 'row'`, `alignItems: 'center'` |

---

## Example Usage

```javascript
import {View, Text} from 'react-native';
import { CSS } from '~/src/theme/styles';

const index = ()=>{
 return(
  <View style={[CSS.row]}>
   <Text style={[CSS.colorPastelBlue]}>Hello</Text>
   <Text style={[CSS.colorBlack]}>World!</Text>
  </View>
)}


