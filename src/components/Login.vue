<style scoped>
  .login-wrapper {
    display: flex;
    justify-content: center;
    align-items: center;
    height: 100vh;
    background-color: #121212;
  }

  .card {
    background-image: linear-gradient(163deg, #00ff75 0%, #3700ff 100%);
    border-radius: 22px;
    padding: 5px;
    transition: all 0.3s;
  }

  .card2 {
    background-color: #171717;
    border-radius: 20px;
    padding: 2em;
    width: 100%;
    max-width: 400px;
    box-sizing: border-box;
  }

  .card:hover {
    box-shadow: 0px 0px 30px 1px rgba(0, 255, 117, 0.3);
  }

  #heading {
    text-align: center;
    margin-bottom: 1.5em;
    color: white;
    font-size: 1.5em;
  }

  .form {
    display: flex;
    flex-direction: column;
    gap: 1em;
  }

  .field {
    display: flex;
    align-items: center;
    gap: 0.8em;
    padding: 0.8em 1em;
    border-radius: 25px;
    background-color: #252525;
    box-shadow: inset 2px 5px 10px rgb(5, 5, 5);
  }

  .input-icon {
    height: 1.2em;
    width: 1.2em;
    fill: white;
  }

  .input-field {
    background: none;
    border: none;
    outline: none;
    width: 100%;
    color: #d3d3d3;
    font-size: 1em;
  }

  .btn {
    display: flex;
    justify-content: space-between;
    gap: 1em;
    margin-top: 1em;
  }

  .button1,
  .button2,
  .button3 {
    flex: 1;
    padding: 0.6em;
    border-radius: 5px;
    border: none;
    outline: none;
    background-color: #252525;
    color: white;
    transition: background-color 0.3s ease;
    cursor: pointer;
  }

  .button1:hover,
  .button2:hover {
    background-color: black;
  }

  .button3 {
    margin-top: 1em;
    width: 100%;
  }

  .button3:hover {
    background-color: red;
  }
</style>


<template>
  <div class="login-wrapper">
    <div class="card">
      <div class="card2">
        <form class="form">
          <p id="heading">Login</p>

          <div class="field">
            <svg class="input-icon" viewBox="0 0 16 16" fill="currentColor" xmlns="http://www.w3.org/2000/svg">
              <path
                d="M13.106 7.222c0-2.967-2.249-5.032-5.482-5.032-3.35 0-5.646 2.318-5.646 5.702 0 3.493 2.235 5.708 5.762 5.708.862 0 1.689-.123 2.304-.335v-.862c-.43.199-1.354.328-2.29.328-2.926 0-4.813-1.88-4.813-4.798 0-2.844 1.921-4.881 4.594-4.881 2.735 0 4.608 1.688 4.608 4.156 0 1.682-.554 2.769-1.416 2.769-.492 0-.772-.28-.772-.76V5.206H8.923v.834h-.11c-.266-.595-.881-.964-1.6-.964-1.4 0-2.378 1.162-2.378 2.823 0 1.737.957 2.906 2.379 2.906.8 0 1.415-.39 1.709-1.087h.11c.081.67.703 1.148 1.503 1.148 1.572 0 2.57-1.415 2.57-3.643zm-7.177.704c0-1.197.54-1.907 1.456-1.907.93 0 1.524.738 1.524 1.907S8.308 9.84 7.371 9.84c-.895 0-1.442-.725-1.442-1.914z">
              </path>
            </svg>
            <input type="text" class="input-field" placeholder="Username" autocomplete="off" />
          </div>

          <div class="field">
            <svg class="input-icon" viewBox="0 0 16 16" fill="currentColor" xmlns="http://www.w3.org/2000/svg">
              <path
                d="M8 1a2 2 0 0 1 2 2v4H6V3a2 2 0 0 1 2-2zm3 6V3a3 3 0 0 0-6 0v4a2 2 0 0 0-2 2v5a2 2 0 0 0 2 2h6a2 2 0 0 0 2-2V9a2 2 0 0 0-2-2z">
              </path>
            </svg>
            <input type="password" class="input-field" placeholder="Password" />
          </div>

          <div class="btn">
            <button class="button1">Login</button>
            <button class="button2">Sign Up</button>
          </div>

          <button class="button3">Forgot Password</button>
        </form>
      </div>
    </div>
  </div>
</template>


