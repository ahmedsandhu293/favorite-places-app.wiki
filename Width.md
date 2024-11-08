| Class          | Property        |
|----------------|-----------------|
| `width10`      | width: '10%'     |
| `width11`      | width: '11%'     |
| `width15`      | width: '15%'     |
| `width17`      | width: '17%'     |
| `width20`      | width: '20%'     |
| `width23`      | width: '23%'     |
| `width24`      | width: '24%'     |
| `width25`      | width: '25%'     |
| `width30`      | width: '30%'     |
| `width35`      | width: '35%'     |
| `width40`      | width: '40%'     |
| `width45`      | width: '45%'     |
| `width50`      | width: '50%'     |
| `width56`      | width: '56%'     |
| `width60`      | width: '60%'     |
| `width65`      | width: '65%'     |
| `width70`      | width: '70%'     |
| `widthAuto`    | width: 'auto'    |
| `fullWidth`    | width: '100%'    |
| `width75`      | width: '75%'     |
| `width77`      | width: '77%'     |
| `width80`      | width: '80%'     |
| `width85`      | width: '85%'     |
| `width87`      | width: '88%'     |
| `width90`      | width: '90%'     |
| `width91_6`    | width: '91.666667%' |
| `width95`      | width: '95%'     |
| `width96`      | width: '96%'     |
| `width97`      | width: '97%'     |
| `width98`      | width: '98%'     |
| `width99`      | width: '99%'     |
| `halfWidth`    | width: '50%'     |
| `quaterWidth`  | width: '30%'     |
| `quaterWidthplus` | width: '40%'   |
| `width4`       | width: 4         |
| `width5`       | width: 5         |
| `width6`       | width: 6         |
| `width8`       | width: 8         |


---

## Example Usage

```javascript
import {Pressable, Text} from 'react-native';
import { CSS } from '~/src/theme/styles';

const index = ()=>{
 return(
  <Pressable style={[CSS.fullWidth, CSS.goldenBorder, CSS.borderW1, CSS.borderRadius5]}>
   <Text>Hello World!</Text>
  </Pressable>
)}
