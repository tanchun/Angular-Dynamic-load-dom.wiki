1.use ng-include  two way binding

Html: <div ng-include="'app/views/templates/'+title+'.html'"></div>
  JS:$scope.title = "_activity";


2.use directive load template
E - 元素名称： <my-directive></my-directive>
A - 属性名： <div my-directive=”exp”></div>
C - class名： <div class=”my-directive:exp;”></div>
M - 注释 ： <!-- directive: my-directive exp -->

html:
<includpage expander-title="title"></includpage>
js:
.directive('includpage', function() {
	    return {
	        restrict: 'EA',
	        scope : {
	            titlea : '=expanderTitle'
	        },
	        
	      /* templateUrl: function(elem,attrs) {
	      		console.log('wq ni',attrs.expanderTitle);
	           return 'app/views/templates/{{titlea}}.html' ;
	       },*/
	        //template:'<div class="title">{{titlea}}</div>',
	        //template:{{title}},
	        //templateUrl: '{{title}}',
	        //replace: true
	        //,
	        link: function(scope, element, attrs) {
	           scope.getContentUrl = function() {
	                return 'app/views/templates/'+scope.titlea+'list.html';
	           }
	        },
	        template: '<div ng-include="getContentUrl()"></div>'
	    };
	})

controller:
self.title =  'aaa';



.directive('hymn', function() {
   return {
       restrict: 'E',
       link: function(scope, element, attrs) {
           scope.contentUrl = 'content/excerpts/hymn-' + attrs.ver + '.html';
           attrs.$observe("ver",function(v){
               scope.contentUrl = 'content/excerpts/hymn-' + v + '.html';
           });
       },
       template: '<div ng-include="contentUrl"></div>'
   }
});

