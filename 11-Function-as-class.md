We can treat function as a class in Javascript.

<pre>
function foo() {
    this.value = 'Hello, world';

    this.bar = function() {
        //alert(this.value);
        console.log(this.value);
    }
}

var inst = new foo();
inst.bar();

</pre>