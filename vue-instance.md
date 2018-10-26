```
const vm = new Vue({
  el: '#app',        // el: 用來掛載vue instance的元素
  components: { },   // components: 用來定義子元件
  data: { },         // data: 要綁定的資料
  props: { },        // props: 用來接收外部資料的屬性
  methods: { },      // methods: 用來定義在vue instance內使用的函數(方法)
  watch: { },        // watch: 用來觀察在vue instance內資料的變動
  computed: { },     // computed: 自動為內部資料計算過的屬性
  template: '...'    // template: 提供vue instance編譯後的樣板
});
```