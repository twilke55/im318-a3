<hr>
<script>
    import {onMount} from 'svelte';
    let todoItem = $state('');
    let todoList = $state([]);
    let storedList;

    //load local storage on launch
    onMount(() => {
        storedList = localStorage.getItem('storedList');
        if (storedList) {
            todoList = JSON.parse(storedList);
        }
    })

    //storage updates after every change
    function updateStorage() {
        return storedList = localStorage.setItem('storedList', JSON.stringify(todoList));
    }

    function addItem(event){
        //prevent form destroying page
        event.preventDefault();

        //if statement to prevent null objects from being added to the list
        if(todoItem != ""){

        //add items to list
        todoList = [...todoList, {
            text: todoItem,
            done: false
        }];
    }
        //document.createElement('hr');

        //clear item from list
        todoItem = '';

        updateStorage();
    }
    $inspect(todoList); 

    //remove any item
    function removeItem(index){
        todoList.splice(index,1);
        updateStorage();
    }

    //remove done items
    function removeDone(){
        todoList = todoList.filter(item => !item.done);
        updateStorage();
        
    }

    //remove all items
    function removeAll(){
        todoList = "";
        updateStorage();
    }

    //move item up in list
    function prioItem(index){
        const [item] = todoList.splice(index,1);
        todoList.unshift(item);
        updateStorage();
    }
    
</script>

<form onsubmit={addItem}>
    <input type="text" name="todo-item" id="todo-item" bind:value={todoItem}>
    <button type="submit" class="extra">Add Item</button>
    
</form>

<hr>

<div class="todo-list">
    <ul>
        {#each todoList as item, index}
            <li>
                <input type="checkbox" bind:checked={item.done}>
                <span class:done={item.done}>{item.text}</span>
                <button type="button" class="delete" onclick={() => removeItem(index)}>x</button>
                <button type="button" class="delete" onclick={()=> prioItem(index)}>&uarr;</button>
                <hr>
            </li>
        {/each}
    </ul>
    
    
</div>
<button type="button" class="extra" onclick={()=> removeDone()}>Clear done items</button>
<button type="button" class="extra" onclick={()=> removeAll()}>Clear all items</button>
<hr>

<style>
    .done{
        color:rgb(174, 174, 174);
        text-decoration: line-through;
    }
</style>
