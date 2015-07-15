1.use ng-include  two way binding

Html: <div ng-include="'app/views/templates/'+title+'.html'"></div>
  JS:$scope.title = "_activity";


2.use directive load template
E - 元素名称： <my-directive></my-directive>
A - 属性名： <div my-directive=”exp”></div>
C - class名： <div class=”my-directive:exp;”></div>
M - 注释 ： <!-- directive: my-directive exp -->


