```smarty
{$num = 10}

{while $num-- > 0}
   {if $num == 3}  {* end on 3*}
      {break}
   {/if}
	
   {if $num == 7}  {* skip 7 *}
      {continue}
   {/if}

   ...

{/while}
```