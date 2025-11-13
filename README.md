# Học Auto Test Với thư viện Cypress

## Cypress là gì?
- Cypress là framework testing end-to-end (E2E) cho web applications, viết bằng JavaScript. Nó chạy trực tiếp trong browser, cho phép test nhanh, đáng tin cậy và dễ debug.

## Cài đặt
```
npm install cypress --save-dev
# hoặc
yarn add cypress --dev

# Mở Cypress lần đầu
npx cypress open
```

## Cấu trúc project
```
cypress/
├── e2e/              # Test files (.cy.js)
├── fixtures/         # Test data (JSON)
├── support/          # Custom commands, helpers
└── cypress.config.js # Configuration
```

### Navigation & Querying:
```bash
cy.visit(url) - Truy cập URL
cy.get(selector) - Tìm element
cy.contains(text) - Tìm theo text
cy.find(selector) - Tìm trong element cha
```
### Actions:
```bash
cy.click() - Click element
cy.type(text) - Nhập text
cy.clear() - Xóa input
cy.check() / cy.uncheck() - Checkbox
cy.select() - Dropdown
```
### Assertions:
```bash
.should('exist') - Element tồn tại
.should('be.visible') - Element hiển thị
.should('have.text', 'Hello') - Kiểm tra text
.should('have.class', 'active') - Kiểm tra class
.should('have.value', 'text') - Kiểm tra value
```
### Network:
``` bash
cy.intercept(url, response) - Mock API
cy.wait('@aliasName') - Đợi request
```

### Debugging
```
cy.pause() - Tạm dừng test
cy.debug() - Mở debugger
.then(console.log) - Log ra console
```


### cy.fixture() 
được dùng để load dữ liệu test từ file trong thư mục cypress/fixtures/. Giúp tách biệt test data khỏi test code, dễ maintain và tái sử dụng.Cú phápjavascriptcy.fixture(filePath)
```
cy.fixture(filePath, encoding)
cy.fixture(filePath, options)
cy.fixture(filePath, encoding, options)
```

### Example
File: cypress/fixtures/users.json
```
cy.fixture('users').then((users) => {
    cy.visit('/login')
    cy.get('#email').type(users.admin.email)
    cy.get('#password').type(users.admin.password)
    cy.get('#submit').click()
  })
  ```


***1. Load trong beforeEach***
```
describe('User Tests', () => {
  let userData
  
  beforeEach(() => {
    cy.fixture('users').then((data) => {
      userData = data
    })
  })
  
  it('test with user data', () => {
    cy.get('#email').type(userData.user.email)
  })
})
```

***2. Sử dụng với alias***
```
beforeEach(() => {
  cy.fixture('users').as('usersData')
})

it('test', function() {
  cy.get('#email').type(this.usersData.admin.email)
})
```

***3. Mock API response***
```
cy.intercept('GET', '/api/users', { fixture: 'users.json' })
```

***4. Load file khác JSON***
```
// Image
cy.fixture('images/logo.png', 'base64')

// Text file
cy.fixture('example.txt', 'utf8')

// CSV
cy.fixture('data.csv')
```


> File formats được support

- json (mặc định)
- js / .mjs / .cjs
- html
- txt
- csv
- png, .jpg, .jpeg, .gif (binary)
- Bất kỳ file nào với encoding được chỉ định

# config dự án
Configuration ***cypress.config.js***
```
const { defineConfig } = require('cypress')

module.exports = defineConfig({
  e2e: {
    baseUrl: 'http://localhost:3000',
    viewportWidth: 1280,
    viewportHeight: 720,
    video: false,
    screenshotOnRunFailure: true,
  }
})
```


# Nâng cao
## 1. Assertions nâng cao
```
// Chai assertions
expect(value).to.equal(10)
expect(array).to.have.length(5)
expect(obj).to.have.property('name')
expect(text).to.include('hello')
expect(text).to.match(/\d+/)

// Cypress assertions
cy.get('.error').should('not.exist')
cy.get('input').should('be.disabled')
cy.get('input').should('have.attr', 'placeholder', 'Email')
cy.get('.list').should('have.length.greaterThan', 3)

// Multiple assertions
cy.get('input')
  .should('be.visible')
  .and('have.value', '')
  .and('have.class', 'form-control')
```

## 2. Xử lý Async & Promise
```
// then() chain
cy.get('.button')
  .then(($btn) => {
    const text = $btn.text()
    // Xử lý với jQuery element
    return text.toLowerCase()
  })
  .should('equal', 'submit')

// wrap() để chain tiếp
cy.wrap({ name: 'John' })
  .its('name')
  .should('equal', 'John')
```

## 3. Network Intercept (quan trọng!)
```
// Intercept và đợi
cy.intercept('POST', '/api/login').as('loginRequest')
cy.get('#submit').click()
cy.wait('@loginRequest').then((interception) => {
  expect(interception.response.statusCode).to.equal(200)
  expect(interception.request.body).to.have.property('email')
})

// Mock response
cy.intercept('GET', '/api/users', {
  statusCode: 200,
  body: [{ id: 1, name: 'John' }]
})

// Delay response (test loading state)
cy.intercept('GET', '/api/data', (req) => {
  req.reply({
    delay: 2000,
    body: { data: 'slow response' }
  })
})

// Modify request
cy.intercept('POST', '/api/data', (req) => {
  req.body.modified = true
  req.continue()
})
```

## 4. Xử lý Elements
```
// Multiple elements
cy.get('.item').each(($el, index) => {
  cy.wrap($el).should('contain', 'Item')
})

// Conditional testing
cy.get('body').then(($body) => {
  if ($body.find('.alert').length > 0) {
    cy.get('.alert').click()
  }
})

// Get text và xử lý
cy.get('.price').invoke('text').then((text) => {
  const price = parseFloat(text.replace('$', ''))
  expect(price).to.be.greaterThan(10)
})

// Scroll
cy.get('.footer').scrollIntoView()
cy.scrollTo('bottom')
cy.scrollTo(0, 500)

// Force actions (bypass visibility check)
cy.get('.hidden').click({ force: true })
```

## 5. Window & Navigation
```
// Get window object
cy.window().then((win) => {
  win.localStorage.setItem('token', 'abc123')
})

// URL
cy.url().should('include', '/dashboard')
cy.location('pathname').should('equal', '/users')

// Back/Forward
cy.go('back')
cy.go('forward')
cy.reload()

// Title
cy.title().should('contain', 'Dashboard')
```

## 6. File Upload
```
// Upload file
cy.get('input[type="file"]')
  .selectFile('cypress/fixtures/image.png')

// Drag & drop
cy.get('input[type="file"]')
  .selectFile('file.pdf', { action: 'drag-drop' })

// Multiple files
cy.get('input[type="file"]')
  .selectFile(['file1.pdf', 'file2.pdf'])
```


## 7. iframes
```
cy.get('iframe').then(($iframe) => {
  const body = $iframe.contents().find('body')
  cy.wrap(body).find('.button').click()
})

// Custom command cho iframe
Cypress.Commands.add('iframe', (selector) => {
  return cy
    .get(`iframe${selector}`)
    .its('0.contentDocument.body')
    .should('not.be.empty')
    .then(cy.wrap)
})

// Sử dụng
cy.iframe('#my-iframe').find('.btn').click()
```


## 8. Authentication & Cookies
```
// Login programmatically (nhanh hơn qua UI)
Cypress.Commands.add('loginByAPI', (email, password) => {
  cy.request({
    method: 'POST',
    url: '/api/login',
    body: { email, password }
  }).then((response) => {
    window.localStorage.setItem('token', response.body.token)
  })
})

// Cookies
cy.setCookie('session_id', '123')
cy.getCookie('session_id').should('have.property', 'value', '123')
cy.clearCookies()

// Session
cy.session('user-login', () => {
  cy.visit('/login')
  cy.get('#email').type('user@test.com')
  cy.get('#password').type('password')
  cy.get('#submit').click()
  cy.url().should('contain', '/dashboard')
})
```

## 9. Environment Variables
```
// cypress.config.js
module.exports = defineConfig({
  e2e: {
    baseUrl: 'http://localhost:3000',
    env: {
      apiUrl: 'http://localhost:4000',
      adminEmail: 'admin@test.com'
    }
  }
})

// Sử dụng
cy.visit(Cypress.env('apiUrl') + '/users')
const email = Cypress.env('adminEmail')

// Command line
npx cypress run --env apiUrl=https://staging.com
```

## 10. Custom Commands nâng cao

``` 
// commands.js
Cypress.Commands.add('login', (email, password) => {
  cy.session([email, password], () => {
    cy.visit('/login')
    cy.get('[data-cy=email]').type(email)
    cy.get('[data-cy=password]').type(password)
    cy.get('[data-cy=submit]').click()
    cy.url().should('not.contain', '/login')
  })
})

// Child command
Cypress.Commands.add('typeAndCheck', { prevSubject: 'element' }, 
  (subject, text) => {
    cy.wrap(subject).clear().type(text)
    cy.wrap(subject).should('have.value', text)
  }
)

// Sử dụng
cy.get('#email').typeAndCheck('test@example.com')
```

## 11. Page Object Model
```
// pages/LoginPage.js
class LoginPage {
  visit() {
    cy.visit('/login')
  }
  
  get emailInput() {
    return cy.get('[data-cy=email]')
  }
  
  get passwordInput() {
    return cy.get('[data-cy=password]')
  }
  
  get submitButton() {
    return cy.get('[data-cy=submit]')
  }
  
  login(email, password) {
    this.emailInput.type(email)
    this.passwordInput.type(password)
    this.submitButton.click()
  }
  
  verifyLoginSuccess() {
    cy.url().should('not.contain', '/login')
    cy.get('[data-cy=user-menu]').should('be.visible')
  }
}

export default new LoginPage()

// Test
import LoginPage from '../pages/LoginPage'

it('should login successfully', () => {
  LoginPage.visit()
  LoginPage.login('user@test.com', 'password123')
  LoginPage.verifyLoginSuccess()
})
```

## 12. Error Handling
```
// Ignore uncaught exceptions
Cypress.on('uncaught:exception', (err, runnable) => {
  // return false to prevent failing the test
  return false
})

// Retry test
it('flaky test', { retries: 2 }, () => {
  // test code
})

// Timeout custom
cy.get('.slow-element', { timeout: 10000 })
```


## 13. Viewport & Screenshots
```
// Responsive testing
cy.viewport(1280, 720)
cy.viewport('iphone-6')
cy.viewport('macbook-15')

// Screenshot
cy.screenshot('login-page')
cy.get('.header').screenshot()
```

## 14. Test Organization
```
describe('User Management', () => {
  context('Admin User', () => {
    beforeEach(() => {
      cy.loginAsAdmin()
    })
    
    it('can create user', () => {})
    it('can delete user', () => {})
  })
  
  context('Regular User', () => {
    beforeEach(() => {
      cy.loginAsUser()
    })
    
    it('cannot access admin panel', () => {})
  })
})

// Skip tests
it.skip('not ready yet', () => {})
it.only('focus on this test', () => {})
```

## 15. Utilities hữu ích
```
// Random data
const randomEmail = `user${Date.now()}@test.com`
const randomString = Math.random().toString(36).substring(7)

// Task (Node.js code)
// cypress.config.js
setupNodeEvents(on, config) {
  on('task', {
    log(message) {
      console.log(message)
      return null
    },
    queryDb(query) {
      return db.execute(query)
    }
  })
}

// Test
cy.task('log', 'Custom message')
cy.task('queryDb', 'SELECT * FROM users')
```
