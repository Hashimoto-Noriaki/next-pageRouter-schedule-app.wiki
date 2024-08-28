## ESLint の導入
Next.js には、ESLint が組み込まれているので、まずは eslint パッケージをインストールして設定を確認。
```
npm install eslint --save-dev
```

Next.js の初期設定では、プロジェクトルートに .eslintrc.json というファイルが生成。必要に応じて、カスタマイズ。

## Prettier の導入
次に、Prettier を導入。
```
npm install --save-dev prettier
```

### ESLint と Prettier の統合
```
npm install --save-dev eslint-config-prettier eslint-plugin-prettier
```

### .eslintrc.json
```.eslintrc.json
{
  "extends": ["eslint:recommended", "next/core-web-vitals", "prettier"],
  "plugins": ["prettier"],
  "rules": {
    "no-console": "error",
    "@next/next/no-img-element": "off",
    "prettier/prettier": ["error"]
  },
  "ignorePatterns": [
    "src/components/digital-agency/**/*",
    "package.json",
    "package-lock.json",
    "tsconfig.json",
    ".eslintrc.json",
    "src/components/HTMLComponentWithScript.jsx"
  ]
}
```

### package.json
```package.json
"scripts": {
   #省略
    "lint": "next lint",
    "format": "prettier --write --ignore-path .gitignore './**/*.{js,jsx,ts,tsx,json}'"
  },
```

```prettierrc.json
{
  "semi": true,
  "singleQuote": true,
  "trailingComma": "none",
  "tabWidth": 2,
  "printWidth": 80,
  "useTabs": false
}
```


