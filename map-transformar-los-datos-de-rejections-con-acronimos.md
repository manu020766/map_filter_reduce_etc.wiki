```        
var rejectionReasons = [
  {
    rejectionReasonId: 1,
    descripcion: {"en": "Buy another brand by price", "es": "Compra otra marca por precio"},
    AcronymsReasons: {"en": "by price", "es": "por precio"},
    salesProcessCode: "001"
  },
  {
    rejectionReasonId: 1,
    descripcion: {"en": "Buy another brand by price", "es": "Compra otra marca por precio"},
    AcronymsReasons: {"en": "by price", "es": "por precio"},
    salesProcessCode: "002"
  },
  {
    rejectionReasonId: 2,
    descripcion: {"en": "Buy another brand by price2", "es": "Compra otra marca por precio2"},
    AcronymsReasons: {"en": "by price2", "es": "por precio2"},
    salesProcessCode: "003"
  }
]


const groupBy = (array, key) => {
 
  return array.reduce((result, currentValue) => {
    (result[currentValue[key]] = result[currentValue[key]] || []).push(currentValue);

    return result;
  }, {}); 
};

//-----------------------------------------------------------------------
const descripciones = groupBy(rejectionReasons, 'rejectionReasonId');
//console.log(descripciones)
//-----------------------------------------------------------------------

  let descripcionAcronymsReasons = {}

  Object.keys(descripciones).forEach(desId => {
    let item = createItem(descripciones[desId], desId)
    descripcionAcronymsReasons[desId] = item
  })
  

function createItem (reasonArray, desId) {
  return {
    description: reasonArray[0].descripcion,
    acronymsReason: reasonArray[0].AcronymsReasons
  }
}

console.log(descripcionAcronymsReasons)
console.log('-------------------------')

console.log(descripcionAcronymsReasons[1])
console.log('-------------------------')
console.log(descripcionAcronymsReasons[2])
console.log('-------------------------')
```












