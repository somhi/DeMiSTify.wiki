# Vivado common errors when porting from Quartus 

#### WIP

```sh
#[Synth 8-2577] procedural assignment to a non-register VGA_VS is not permitted, left-hand side should be reg/integer/time/genvar 
edit file and change VGA_VS (or whatever wire signal is specified in the error) to reg type if is assigned inside an always block

#[Synth 8-11013] non-locally static choice of an array aggregate expression is allowed only when there are no other choices for the association
-- add_RD_WS <= (queue_depth => '1', (queue_depth-1) => '1', others => '0');
add_RD_WS(queue_depth) <= '1'; 
add_RD_WS(queue_depth-1) <= '1';
add_RD_WS(queue_depth-2 downto 0) <= (others => '0');




```

