## Text Alignment

| Class         | CSS Property             | Value            |
|---------------|--------------------------|------------------|
| `textCenter`  | `text-align`             | `center`         |
| `textJustify` | `text-align`             | `justify`        |
| `textLeft`    | `text-align`             | `left`           |
| `textRight`   | `text-align`             | `right`          |

---

## Example Usage

```javascript
import { CSS } from '~/src/theme/styles';

const index = ()=>{
 return(
  <View>
   <Text style={[CSS.textCenter]}>Hello World!</Text>
  </View>
)}