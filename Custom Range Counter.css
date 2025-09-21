let fromUserInputEl = document.getElementById("fromUserInput");
let toUserInputEl = document.getElementById("toUserInput");
let counterTextEl = document.getElementById("counterText");
let startBtnEl = document.getElementById('startBtn');

function displayNumbers(start, end) {
    let curCount = start;
    counterTextEl.textContent = curCount;
    let timerId = setInterval(function() {
        if (curCount < end) {
            curCount += 1;
            counterTextEl.textContent = curCount;
        } else {
            clearInterval(timerId);
        }
    }, 1000);
}

function onClickStart() {
    let fromVal = fromUserInputEl.value;
    let toVal = toUserInputEl.value;
    if (fromVal === "") {
        alert("Please enter a value");
    } else if (toVal === "") {
        alert("Please Enter a value");
    } else {
        let fromValInt = parseInt(fromVal);
        let toValInt = parseInt(toVal);

        displayNumbers(fromValInt, toValInt);
    }

}