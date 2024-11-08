## Border Radius

| Class                | Border Radius                          |
|----------------------|----------------------------------------|
| `borderRadius1`      | borderRadius: wp('1%')                 |
| `borderRadius1_5`    | borderRadius: wp('1.5%')               |
| `borderRadius2`      | borderRadius: wp('2%')                 |
| `borderLeftRadius2`  | borderTopLeftRadius: wp('2%'), borderBottomLeftRadius: wp('2%') |
| `borderRightRadius2` | borderTopRightRadius: wp('2%'), borderBottomRightRadius: wp('2%') |
| `borderRadius3`      | borderRadius: wp('3%')                 |
| `borderRadius4`      | borderRadius: wp('4%')                 |
| `borderRadius5`      | borderRadius: wp('5%')                 |
| `borderTopRadius4`   | borderTopRightRadius: wp('4%'), borderTopLeftRadius: wp('4%') |
| `borderTopRadius5`   | borderTopRightRadius: wp('5%'), borderTopLeftRadius: wp('5%') |
| `borderRadius6`      | borderRadius: wp('6%')                 |
| `borderRadius7`      | borderRadius: wp('7%')                 |
| `borderRadius8`      | borderRadius: wp('8%')                 |
| `borderTopRadius8`   | borderTopLeftRadius: wp('8%'), borderTopRightRadius: wp('8%') |
| `borderRadius9`      | borderRadius: wp('9%')                 |
| `borderRadius10`     | borderRadius: wp('10%')                |
| `borderRadius11`     | borderRadius: wp('11%')                |
| `borderRadius12`     | borderRadius: wp('12%')                |
| `borderRadius13`     | borderRadius: wp('13%')                |
| `borderRadius14`     | borderRadius: wp('14%')                |
| `borderRadius15`     | borderRadius: wp('15%')                |
| `borderRadius16`     | borderRadius: wp('16%')                |
| `borderRadius50`     | borderRadius: wp('50%')                |

---

## Example Usage

```javascript
import {Pressable, Text} from 'react-native';
import { CSS } from '~/src/theme/styles';

const index = ()=>{
 return(
  <Pressable style={[CSS.goldenBorder, CSS.borderW1, CSS.borderRadius5]}>
   <Text>Hello World!</Text>
  </Pressable>
)}
