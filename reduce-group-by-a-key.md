```
const avion = [
  {
    airbusId: '1',
    descripcion: 'primer airbus 1',
    vuelo: '001'
  },
  {
    airbusId: '1',
    descripcion: 'primera rejection 1',
    vuelo: '002'
 
  },
  {
    airbusId: '2',
    descripcion: 'primera rejection 2',
    vuelo: '003'
  },
];

const groupBy = (array, key) => {
 
  return array.reduce((result, currentValue) => {
    (result[currentValue[key]] = result[currentValue[key]] || []).push(currentValue);

    return result;
  }, {}); 
};


const personGroupedByColor = groupBy(avion, 'airbusId');

console.log(personGroupedByColor)

{
  1: [{
  airbusId: "1",
  descripcion: "primer airbus 1",
  vuelo: "001"
}, {
  airbusId: "1",
  descripcion: "primera rejection 1",
  vuelo: "002"
}],
  2: [{
  airbusId: "2",
  descripcion: "primera rejection 2",
  vuelo: "003"
}]
}
```