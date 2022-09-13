![Wiki Filters](https://user-images.githubusercontent.com/65062119/189841067-205025a8-18b9-40a8-8c0c-18517d3f4e3f.png)

## Example Sections

```
    Filters:
      Anti_IP: '\b[0-9]{1,3}(\.|dot|\(dot\)|-|;|:|,|(\W|\d|_)*\s)+[0-9]{1,3}(\.|dot|\(dot\)|-|;|:|,|(\W|\d|_)*\s)+[0-9]{1,3}(\.|dot|\(dot\)|-|;|:|,|(\W|\d|_)*\s)+[0-9]{1,3}\b'
      Anti_URL: '[a-zA-Z0-9\-\.]+\s?(\.|dot|\(dot\)|-|;|:|,)\s?(com|org|net|cz|co|uk|sk|biz|mobi|xxx|eu|me|io|tk|xyz|online|store)\b'
      Anti_Bitch: '\bb(i|!)tch'
      Anti_Asshole: '\bass\b|\basshole'
      Anti_Fuck: '\b(f+(\W|\d|_)*u+(\W|\d|_)*c+(\W|\d|_)*k+(\W|\d|_)*)'
      Anti_Kokot: '\b(k+(\W|\d|_)*o+(\W|\d|_)*k+(\W|\d|_)*o+(\W|\d|_)*t+(\W|\d|_)*)'
      YOUR_OWN_FILTER: 'REGEX'
```

## Explanations

> How to add my own Filter?

1. You can go to the Google and find some and then you can simply add it.
2. Make your own Filter with my example:
![filter](https://user-images.githubusercontent.com/65062119/189843536-f683eeba-a1c1-4224-817e-0b89059aea4f.png)

Each sections must start with \b( and end with ). Then you can simply start to typing your word, for example "stupid" and next to the each character you need to add `+(\W|\d|_)*`. It will look like this `\b(s+(\W|\d|_)*t+(\W|\d|_)*u+(\W|\d|_)*p+(\W|\d|_)*i+(\W|\d|_)*d+(\W|\d|_)*)`
