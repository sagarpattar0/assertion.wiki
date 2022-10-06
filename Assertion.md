`property p;    
  @(posedge clk) a \|-> ##1 b ##1 b ##1 b;    
endproperty    
a: assert property(p);`    


<!--EndFragment-->
</body>
</html>
