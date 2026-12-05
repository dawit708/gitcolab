# RTK Query in Expo React Native: A Step-by-Step Guide

**Stack:** Expo (React Native, TypeScript) · Drawer navigation · RTK Query · Axios · Zod · React Hook Form
**Backend:** Java Servlet (IntelliJ) · PostgreSQL (images stored in the database)
**Editor:** VS Code (frontend) · IntelliJ IDEA (backend)

The app you will build has a **Home** screen, a **Features** screen (list, delete), and a **Feature Form** screen (add and edit, with image upload).

```ts
export type Feature = {
  featureId: string;
  title: string;
  description: string;
  image: string;
};
```

---

## Table of Contents

1. [Big picture: how the pieces fit](#1-big-picture)
2. [Prerequisites](#2-prerequisites)
3. [Backend first: PostgreSQL + Servlet](#3-backend-first)
4. [Create the Expo project](#4-create-the-expo-project)
5. [Types and Zod schemas](#5-types-and-zod-schemas)
6. [Axios instance](#6-axios-instance)
7. [RTK Query core concepts](#7-rtk-query-core-concepts)
8. [Axios base query](#8-axios-base-query)
9. [The API slice (endpoints, tags)](#9-the-api-slice)
10. [Redux store and Provider](#10-redux-store-and-provider)
11. [Drawer navigation](#11-drawer-navigation)
12. [Home screen](#12-home-screen)
13. [Features screen (query + delete mutation)](#13-features-screen)
14. [Form with React Hook Form + Zod + image picker](#14-feature-form-screen)
15. [Saving images in PostgreSQL: options and trade-offs](#15-saving-images-in-postgresql)
16. [Run and test everything](#16-run-and-test)
17. [Advanced topics](#17-advanced-topics)
18. [Troubleshooting](#18-troubleshooting)
19. [Cheat sheet and practice exercises](#19-cheat-sheet-and-exercises)

---

## 1. Big picture

```
 Screen (React)                RTK Query                    Axios               Servlet            PostgreSQL
 ──────────────               ───────────                  ───────             ─────────          ────────────
 useGetFeaturesQuery()  ───►  cache lookup                                                      
                               miss? run endpoint  ───►  api.request()  ───►  doGet()     ───►   SELECT ...
 renders data           ◄───  store + cache result ◄───  response.data  ◄───  JSON         ◄───   rows
```

Why RTK Query?

| Without RTK Query | With RTK Query |
|---|---|
| `useState` + `useEffect` + `try/catch` in every screen | One hook call gives `data`, `isLoading`, `error` |
| Manual refetch after add/delete | **Tags** refetch automatically |
| Same data fetched twice by two screens | One shared **cache** |
| Hand-written loading flags | Built-in `isLoading`, `isFetching`, `isSuccess`, `isError` |

Why Axios inside RTK Query? RTK Query's default `fetchBaseQuery` uses `fetch`. You asked for Axios, so we write a small **custom base query** that calls Axios. Everything else in RTK Query stays the same.

---

## 2. Prerequisites

| Tool | Notes |
|---|---|
| Node.js (LTS) + npm | `node -v` |
| Expo Go app on your phone (or an emulator) | Phone and PC must be on the **same Wi-Fi** |
| JDK 17+ | For the servlet |
| Apache Tomcat 10.1+ | Uses the `jakarta.servlet` package. For Tomcat 9, replace `jakarta.` with `javax.` |
| IntelliJ IDEA | Ultimate has Tomcat support built in. Community edition: install the **Smart Tomcat** plugin |
| PostgreSQL + pgAdmin | Default port 5432 |

---

## 3. Backend first

Build and test the backend before touching React Native. Then any problem later is a frontend problem.

### 3.1 Database

Run in pgAdmin (Query Tool):

```sql
CREATE DATABASE featuredb;
-- connect to featuredb, then:

CREATE TABLE features (
    feature_id   VARCHAR(36)  PRIMARY KEY,
    title        VARCHAR(100) NOT NULL,
    description  VARCHAR(500) NOT NULL,
    image_data   BYTEA,                         -- the image bytes
    image_type   VARCHAR(50),                   -- e.g. image/jpeg
    created_at   TIMESTAMP NOT NULL DEFAULT now(),
    updated_at   TIMESTAMP NOT NULL DEFAULT now()
);
```

`BYTEA` is PostgreSQL's type for binary data. The API will never put the bytes inside the JSON. Instead the JSON contains an **image URL**, and a separate endpoint streams the bytes. This keeps your list response small and lets the phone cache images.

### 3.2 Maven project (IntelliJ)

Create a **Maven** project (packaging `war`), name it `feature-server`. In `pom.xml`:

```xml
<packaging>war</packaging>

<dependencies>
    <dependency>
        <groupId>jakarta.servlet</groupId>
        <artifactId>jakarta.servlet-api</artifactId>
        <version>6.0.0</version>
        <scope>provided</scope>
    </dependency>
    <dependency>
        <groupId>org.postgresql</groupId>
        <artifactId>postgresql</artifactId>
        <version>42.7.4</version>
    </dependency>
    <dependency>
        <groupId>com.google.code.gson</groupId>
        <artifactId>gson</artifactId>
        <version>2.11.0</version>
    </dependency>
</dependencies>
```

(Use the newest stable versions you can find on Maven Central.)

Package layout:

```
src/main/java/com/example/featureapp/
    Feature.java
    DbUtil.java
    FeatureDao.java
    FeatureServlet.java
    CorsFilter.java
```

### 3.3 `Feature.java`

```java
package com.example.featureapp;

public class Feature {
    public String featureId;
    public String title;
    public String description;
    public String image;   // a URL, built by the server
}
```

Gson serializes public fields, so the JSON keys match the TypeScript type exactly.

### 3.4 `DbUtil.java`

```java
package com.example.featureapp;

import java.sql.Connection;
import java.sql.DriverManager;
import java.sql.SQLException;

public class DbUtil {
    private static final String URL  = "jdbc:postgresql://localhost:5432/featuredb";
    private static final String USER = "postgres";
    private static final String PASS = "your_password";

    static {
        try { Class.forName("org.postgresql.Driver"); }
        catch (ClassNotFoundException e) { throw new RuntimeException(e); }
    }

    public static Connection getConnection() throws SQLException {
        return DriverManager.getConnection(URL, USER, PASS);
    }
}
```

Fine for learning. For real apps use a connection pool such as HikariCP (see Advanced).

### 3.5 `FeatureDao.java`

```java
package com.example.featureapp;

import java.sql.*;
import java.util.ArrayList;
import java.util.List;
import java.util.UUID;

public class FeatureDao {

    /** Builds the image URL. The ?v= part changes when the image changes, so the phone never shows a stale picture. */
    private static String imageUrl(String baseUrl, String id, long version) {
        return baseUrl + "/api/features/" + id + "/image?v=" + version;
    }

    private static Feature map(ResultSet rs, String baseUrl) throws SQLException {
        Feature f = new Feature();
        f.featureId = rs.getString("feature_id");
        f.title = rs.getString("title");
        f.description = rs.getString("description");
        f.image = imageUrl(baseUrl, f.featureId, rs.getLong("v"));
        return f;
    }

    private static final String SELECT_COLS =
        "feature_id, title, description, (extract(epoch from updated_at) * 1000)::bigint AS v";

    public static List<Feature> findAll(String baseUrl) throws SQLException {
        String sql = "SELECT " + SELECT_COLS + " FROM features ORDER BY created_at DESC";
        List<Feature> list = new ArrayList<>();
        try (Connection c = DbUtil.getConnection();
             PreparedStatement ps = c.prepareStatement(sql);
             ResultSet rs = ps.executeQuery()) {
            while (rs.next()) list.add(map(rs, baseUrl));
        }
        return list;
    }

    public static Feature findById(String id, String baseUrl) throws SQLException {
        String sql = "SELECT " + SELECT_COLS + " FROM features WHERE feature_id = ?";
        try (Connection c = DbUtil.getConnection(); PreparedStatement ps = c.prepareStatement(sql)) {
            ps.setString(1, id);
            try (ResultSet rs = ps.executeQuery()) {
                return rs.next() ? map(rs, baseUrl) : null;
            }
        }
    }

    public static String insert(String title, String description, byte[] image, String type) throws SQLException {
        String id = UUID.randomUUID().toString();
        String sql = "INSERT INTO features (feature_id, title, description, image_data, image_type) VALUES (?,?,?,?,?)";
        try (Connection c = DbUtil.getConnection(); PreparedStatement ps = c.prepareStatement(sql)) {
            ps.setString(1, id);
            ps.setString(2, title);
            ps.setString(3, description);
            ps.setBytes(4, image);
            ps.setString(5, type);
            ps.executeUpdate();
        }
        return id;
    }

    /** image may be null: then the old image is kept. */
    public static boolean update(String id, String title, String description, byte[] image, String type) throws SQLException {
        String sql = "UPDATE features SET title = ?, description = ?, " +
                     "image_data = COALESCE(?::bytea, image_data), " +
                     "image_type = COALESCE(?, image_type), updated_at = now() " +
                     "WHERE feature_id = ?";
        try (Connection c = DbUtil.getConnection(); PreparedStatement ps = c.prepareStatement(sql)) {
            ps.setString(1, title);
            ps.setString(2, description);
            ps.setBytes(3, image);
            ps.setString(4, type);
            ps.setString(5, id);
            return ps.executeUpdate() > 0;
        }
    }

    public static boolean delete(String id) throws SQLException {
        try (Connection c = DbUtil.getConnection();
             PreparedStatement ps = c.prepareStatement("DELETE FROM features WHERE feature_id = ?")) {
            ps.setString(1, id);
            return ps.executeUpdate() > 0;
        }
    }

    /** Returns {bytes, contentType} or null. */
    public static Object[] findImage(String id) throws SQLException {
        String sql = "SELECT image_data, image_type FROM features WHERE feature_id = ?";
        try (Connection c = DbUtil.getConnection(); PreparedStatement ps = c.prepareStatement(sql)) {
            ps.setString(1, id);
            try (ResultSet rs = ps.executeQuery()) {
                if (rs.next() && rs.getBytes("image_data") != null) {
                    return new Object[]{ rs.getBytes("image_data"), rs.getString("image_type") };
                }
                return null;
            }
        }
    }
}
```

Always use `PreparedStatement` with `?`. Never build SQL by joining strings (SQL injection).

### 3.6 `FeatureServlet.java`

| Method | URL | Purpose |
|---|---|---|
| GET | `/api/features` | List |
| GET | `/api/features/{id}` | One feature |
| GET | `/api/features/{id}/image` | Image bytes |
| POST | `/api/features` | Create (multipart) |
| POST | `/api/features/{id}` | Update (multipart) |
| DELETE | `/api/features/{id}` | Delete |

Update uses **POST** (not PUT) because Tomcat only parses multipart bodies for POST requests by default.

```java
package com.example.featureapp;

import com.google.gson.Gson;
import jakarta.servlet.annotation.MultipartConfig;
import jakarta.servlet.annotation.WebServlet;
import jakarta.servlet.http.*;
import java.io.IOException;
import java.util.Map;

@WebServlet("/api/features/*")
@MultipartConfig(maxFileSize = 5 * 1024 * 1024, maxRequestSize = 6 * 1024 * 1024)
public class FeatureServlet extends HttpServlet {

    private final Gson gson = new Gson();

    private String baseUrl(HttpServletRequest req) {
        // Uses the host the phone actually called (10.0.2.2, 192.168.x.x ...), so image URLs always work.
        return req.getScheme() + "://" + req.getServerName() + ":" + req.getServerPort() + req.getContextPath();
    }

    private void json(HttpServletResponse resp, int status, Object body) throws IOException {
        resp.setStatus(status);
        resp.setContentType("application/json");
        resp.setCharacterEncoding("UTF-8");
        resp.getWriter().write(gson.toJson(body));
    }

    private void error(HttpServletResponse resp, int status, String msg) throws IOException {
        json(resp, status, Map.of("message", msg));
    }

    @Override
    protected void doGet(HttpServletRequest req, HttpServletResponse resp) throws IOException {
        String path = req.getPathInfo();   // null, "/", "/{id}", "/{id}/image"
        try {
            if (path == null || path.equals("/")) {
                json(resp, 200, FeatureDao.findAll(baseUrl(req)));
                return;
            }
            String[] parts = path.substring(1).split("/");
            String id = parts[0];

            if (parts.length == 2 && parts[1].equals("image")) {
                Object[] img = FeatureDao.findImage(id);
                if (img == null) { resp.sendError(404); return; }
                resp.setContentType((String) img[1]);
                resp.setHeader("Cache-Control", "public, max-age=86400");
                resp.getOutputStream().write((byte[]) img[0]);
                return;
            }

            Feature f = FeatureDao.findById(id, baseUrl(req));
            if (f == null) error(resp, 404, "Feature not found");
            else json(resp, 200, f);
        } catch (Exception e) {
            e.printStackTrace();
            error(resp, 500, "Server error");
        }
    }

    @Override
    protected void doPost(HttpServletRequest req, HttpServletResponse resp) throws IOException {
        try {
            String title = req.getParameter("title");
            String description = req.getParameter("description");
            if (title == null || title.isBlank() || description == null || description.isBlank()) {
                error(resp, 400, "Title and description are required");
                return;
            }

            byte[] bytes = null;
            String type = null;
            Part part = req.getPart("image");
            if (part != null && part.getSize() > 0) {
                type = part.getContentType();
                if (type == null || !type.startsWith("image/")) {
                    error(resp, 400, "Only image files are allowed");
                    return;
                }
                bytes = part.getInputStream().readAllBytes();
            }

            String path = req.getPathInfo();
            if (path == null || path.equals("/")) {                    // CREATE
                if (bytes == null) { error(resp, 400, "Image is required"); return; }
                String id = FeatureDao.insert(title.trim(), description.trim(), bytes, type);
                json(resp, 201, FeatureDao.findById(id, baseUrl(req)));
            } else {                                                   // UPDATE
                String id = path.substring(1);
                if (!FeatureDao.update(id, title.trim(), description.trim(), bytes, type)) {
                    error(resp, 404, "Feature not found");
                    return;
                }
                json(resp, 200, FeatureDao.findById(id, baseUrl(req)));
            }
        } catch (Exception e) {
            e.printStackTrace();
            error(resp, 500, "Server error");
        }
    }

    @Override
    protected void doDelete(HttpServletRequest req, HttpServletResponse resp) throws IOException {
        String path = req.getPathInfo();
        if (path == null || path.length() < 2) { error(resp, 400, "Missing id"); return; }
        try {
            if (FeatureDao.delete(path.substring(1))) resp.setStatus(204);
            else error(resp, 404, "Feature not found");
        } catch (Exception e) {
            e.printStackTrace();
            error(resp, 500, "Server error");
        }
    }
}
```

### 3.7 `CorsFilter.java` (needed only if you run Expo **web**)

Native apps do not enforce CORS; browsers do. Adding this filter lets `expo start --web` work too.

```java
package com.example.featureapp;

import jakarta.servlet.*;
import jakarta.servlet.annotation.WebFilter;
import jakarta.servlet.http.*;
import java.io.IOException;

@WebFilter("/*")
public class CorsFilter implements Filter {
    @Override
    public void doFilter(ServletRequest r, ServletResponse s, FilterChain chain) throws IOException, ServletException {
        HttpServletResponse resp = (HttpServletResponse) s;
        HttpServletRequest req = (HttpServletRequest) r;
        resp.setHeader("Access-Control-Allow-Origin", "*");
        resp.setHeader("Access-Control-Allow-Methods", "GET, POST, PUT, DELETE, OPTIONS");
        resp.setHeader("Access-Control-Allow-Headers", "Content-Type, Authorization");
        if ("OPTIONS".equalsIgnoreCase(req.getMethod())) {
            resp.setStatus(200);
            return;
        }
        chain.doFilter(r, s);
    }
}
```

### 3.8 Run on Tomcat and test with curl

In IntelliJ: **Run → Edit Configurations → + → Tomcat Server (Local)** → add the `feature-server:war exploded` artifact → set the application context to `/featureapp`. Run it.

```bash
# list (should be [])
curl http://localhost:8080/featureapp/api/features

# create (use any small jpg on your PC)
curl -X POST http://localhost:8080/featureapp/api/features \
  -F "title=Login" -F "description=Users can sign in securely" -F "image=@photo.jpg;type=image/jpeg"
```

If curl returns JSON, the backend is ready. **Do not continue until this works.**

---

## 4. Create the Expo project

```bash
npx create-expo-app@latest feature-app --template blank-typescript
cd feature-app
```

Install packages. Use `npx expo install` for anything that has native code, because it picks versions compatible with your Expo SDK.

```bash
# Redux Toolkit + RTK Query
npm install @reduxjs/toolkit react-redux

# HTTP, validation, forms
npm install axios zod react-hook-form @hookform/resolvers

# Navigation (drawer)
npm install @react-navigation/native @react-navigation/drawer
npx expo install react-native-screens react-native-safe-area-context react-native-gesture-handler react-native-reanimated react-native-worklets

# Image picker
npx expo install expo-image-picker
```

> The Drawer needs Gesture Handler and Reanimated. Newer Expo SDKs also need `react-native-worklets` (installed above). If `expo install` reports that a package is not needed in your SDK, skip it. Always follow the Expo / React Navigation docs for your SDK version.

### Folder structure

```
feature-app/
├── .env
├── App.tsx
└── src/
    ├── api/
    │   ├── axiosInstance.ts
    │   └── axiosBaseQuery.ts
    ├── store/
    │   ├── store.ts
    │   └── hooks.ts
    ├── services/
    │   └── featuresApi.ts
    ├── schemas/
    │   └── feature.ts
    ├── navigation/
    │   └── DrawerNavigator.tsx
    ├── screens/
    │   ├── HomeScreen.tsx
    │   ├── FeaturesScreen.tsx
    │   └── FeatureFormScreen.tsx
    ├── components/
    │   └── FeatureCard.tsx
    └── utils/
        └── getErrorMessage.ts
```

### Environment variable

Create `.env` in the project root:

```
EXPO_PUBLIC_API_URL=http://192.168.1.10:8080/featureapp/api
```

Which IP address?

| Where the app runs | Host to use |
|---|---|
| Physical phone (Expo Go) | Your PC's LAN IP (`ipconfig` on Windows, look for IPv4), e.g. `192.168.1.10` |
| Android emulator | `10.0.2.2` |
| iOS simulator | `localhost` |

Only variables starting with `EXPO_PUBLIC_` are available in the app. After editing `.env`, restart with `npx expo start -c`.

---

## 5. Types and Zod schemas

Zod does two jobs here: it validates **form input** (with React Hook Form) and it validates **server responses** (inside RTK Query).

`src/schemas/feature.ts`

```ts
import { z } from "zod";

// 1) Shape of data coming FROM the server
export const featureSchema = z.object({
  featureId: z.string(),
  title: z.string(),
  description: z.string(),
  image: z.string(),
});
export const featureListSchema = z.array(featureSchema);

// This is exactly the type you asked for. We derive it from the schema,
// so the runtime check and the TypeScript type can never drift apart.
export type Feature = z.infer<typeof featureSchema>;
// => { featureId: string; title: string; description: string; image: string }

// 2) Shape of data typed INTO the form
export const featureFormSchema = z.object({
  title: z
    .string()
    .trim()
    .min(3, "Title must be at least 3 characters")
    .max(100, "Title must be at most 100 characters"),
  description: z
    .string()
    .trim()
    .min(10, "Description must be at least 10 characters")
    .max(500, "Description must be at most 500 characters"),
  image: z.string().min(1, "Please choose an image"), // local file uri, or existing http url when editing
});

export type FeatureFormValues = z.infer<typeof featureFormSchema>;
```

**Key idea:** `z.infer<typeof schema>` turns a schema into a TypeScript type. Write the rules once, get both validation and types.

---

## 6. Axios instance

`src/api/axiosInstance.ts`

```ts
import axios from "axios";

export const BASE_URL = process.env.EXPO_PUBLIC_API_URL as string;

export const api = axios.create({
  baseURL: BASE_URL,
  timeout: 15000, // fail after 15s instead of hanging forever
});

// Example interceptor: runs before EVERY request.
// Later you can attach a token here (see Advanced > Authentication).
api.interceptors.request.use((config) => {
  if (__DEV__) {
    console.log(`[API] ${config.method?.toUpperCase()} ${config.baseURL}${config.url}`);
  }
  return config;
});
```

Do **not** set a global `Content-Type: application/json` header. Axios chooses the right one per request, and a global JSON header would break image uploads (which must be `multipart/form-data`).

---

## 7. RTK Query core concepts

Read this once before writing code. Everything in RTK Query is built from these ideas.

| Concept | Meaning | Example in our app |
|---|---|---|
| **API slice** | One `createApi(...)` object describing your server | `featuresApi` |
| **Base query** | The function that actually performs a request | Our Axios base query |
| **Endpoint** | One named operation | `getFeatures`, `addFeature` |
| **Query endpoint** | Reads data. Cached. Runs automatically | `getFeatures` |
| **Mutation endpoint** | Changes data. Runs when you call it | `addFeature`, `deleteFeature` |
| **Cache key** | Endpoint name + arguments | `getFeatureById("abc")` has its own cache entry |
| **Tags** | Labels on cached data. Used to invalidate | `providesTags` / `invalidatesTags` |
| **Generated hooks** | `useGetFeaturesQuery`, `useAddFeatureMutation` | Used inside components |

**The tag cycle (the most important idea):**

```
getFeatures      ── providesTags:    "Feature LIST"   (I hold data labelled Feature LIST)
addFeature       ── invalidatesTags: "Feature LIST"   (I changed it: that label is now stale)
                                  │
                                  ▼
RTK Query automatically refetches every query that provides "Feature LIST".
```

You never write "after delete, call refetch". You only declare which data each endpoint **provides** and **invalidates**.

**Query hook result flags:**

| Flag | True when |
|---|---|
| `isLoading` | First load, no data yet |
| `isFetching` | Any request in flight (including background refetch) |
| `isSuccess` | Has data |
| `isError` | Request failed |
| `data` | Latest result |
| `refetch()` | Force a new request |

---

## 8. Axios base query

`src/api/axiosBaseQuery.ts`

```ts
import type { BaseQueryFn } from "@reduxjs/toolkit/query";
import type { AxiosError, AxiosRequestConfig } from "axios";
import { api } from "./axiosInstance";

// What each endpoint's `query()` function may return
export type AxiosBaseQueryArgs = {
  url: string;
  method?: AxiosRequestConfig["method"];
  data?: AxiosRequestConfig["data"];
  params?: AxiosRequestConfig["params"];
  headers?: AxiosRequestConfig["headers"];
};

// What `error` looks like in your components
export type AxiosBaseQueryError = {
  status: number | "NETWORK_ERROR";
  message: string;
};

export const axiosBaseQuery =
  (): BaseQueryFn<AxiosBaseQueryArgs, unknown, AxiosBaseQueryError> =>
  async ({ url, method = "GET", data, params, headers }) => {
    try {
      const result = await api.request({ url, method, data, params, headers });
      return { data: result.data };
    } catch (e) {
      const err = e as AxiosError<{ message?: string }>;
      return {
        error: {
          status: err.response?.status ?? "NETWORK_ERROR",
          message: err.response?.data?.message ?? err.message,
        },
      };
    }
  };
```

The contract is simple: **return `{ data }` on success or `{ error }` on failure. Never throw.**

`src/utils/getErrorMessage.ts`

```ts
export function getErrorMessage(e: unknown): string {
  if (typeof e === "object" && e !== null && "message" in e) {
    return String((e as { message: unknown }).message);
  }
  return "Something went wrong";
}
```

---

## 9. The API slice

`src/services/featuresApi.ts`

```ts
import { createApi } from "@reduxjs/toolkit/query/react";
import { axiosBaseQuery } from "../api/axiosBaseQuery";
import { Feature, featureListSchema, featureSchema } from "../schemas/feature";

export const featuresApi = createApi({
  reducerPath: "featuresApi",          // key in the Redux store
  baseQuery: axiosBaseQuery(),
  tagTypes: ["Feature"],               // declare every tag type you will use
  endpoints: (builder) => ({

    // ───────── READ: list ─────────
    getFeatures: builder.query<Feature[], void>({
      query: () => ({ url: "/features" }),
      // Zod checks the server really sent what we expect
      transformResponse: (raw: unknown) => featureListSchema.parse(raw),
      providesTags: (result) =>
        result
          ? [
              ...result.map(({ featureId }) => ({ type: "Feature" as const, id: featureId })),
              { type: "Feature" as const, id: "LIST" },
            ]
          : [{ type: "Feature" as const, id: "LIST" }],
    }),

    // ───────── READ: one ─────────
    getFeatureById: builder.query<Feature, string>({
      query: (id) => ({ url: `/features/${id}` }),
      transformResponse: (raw: unknown) => featureSchema.parse(raw),
      providesTags: (_result, _error, id) => [{ type: "Feature", id }],
    }),

    // ───────── CREATE ─────────
    addFeature: builder.mutation<Feature, FormData>({
      query: (body) => ({ url: "/features", method: "POST", data: body }),
      invalidatesTags: [{ type: "Feature", id: "LIST" }],
    }),

    // ───────── UPDATE ─────────
    updateFeature: builder.mutation<Feature, { id: string; body: FormData }>({
      query: ({ id, body }) => ({ url: `/features/${id}`, method: "POST", data: body }),
      invalidatesTags: (_result, _error, { id }) => [
        { type: "Feature", id },
        { type: "Feature", id: "LIST" },
      ],
    }),

    // ───────── DELETE ─────────
    deleteFeature: builder.mutation<void, string>({
      query: (id) => ({ url: `/features/${id}`, method: "DELETE" }),
      invalidatesTags: (_result, _error, id) => [
        { type: "Feature", id },
        { type: "Feature", id: "LIST" },
      ],
    }),
  }),
});

// Hooks are generated from endpoint names:
export const {
  useGetFeaturesQuery,
  useGetFeatureByIdQuery,
  useAddFeatureMutation,
  useUpdateFeatureMutation,
  useDeleteFeatureMutation,
} = featuresApi;
```

**What each part does**

- `builder.query<ResultType, ArgType>`: first generic is what you get back, second is what you pass in (`void` means no argument).
- `transformResponse`: reshape or validate the data before it enters the cache. A Zod parse failure shows up as a failed request, so your UI never receives malformed data.
- `providesTags` on the list gives **each item** a tag plus a `LIST` tag. Deleting item `abc` invalidates tag `abc` and `LIST`, so both the list and that item's detail refetch.
- Mutations pass `FormData` as `data`, and Axios sends it as multipart.

---

## 10. Redux store and Provider

`src/store/store.ts`

```ts
import { configureStore } from "@reduxjs/toolkit";
import { setupListeners } from "@reduxjs/toolkit/query";
import { featuresApi } from "../services/featuresApi";

export const store = configureStore({
  reducer: {
    [featuresApi.reducerPath]: featuresApi.reducer,
    // later: auth, settings, ...
  },
  middleware: (getDefault) => getDefault().concat(featuresApi.middleware),
});

setupListeners(store.dispatch); // enables refetchOnReconnect / refetchOnFocus (see Advanced for React Native notes)

export type RootState = ReturnType<typeof store.getState>;
export type AppDispatch = typeof store.dispatch;
```

`src/store/hooks.ts`

```ts
import { useDispatch, useSelector } from "react-redux";
import type { AppDispatch, RootState } from "./store";

export const useAppDispatch = useDispatch.withTypes<AppDispatch>();
export const useAppSelector = useSelector.withTypes<RootState>();
```

`App.tsx`

```tsx
import "react-native-gesture-handler";
import React from "react";
import { Provider } from "react-redux";
import { NavigationContainer } from "@react-navigation/native";
import { store } from "./src/store/store";
import DrawerNavigator from "./src/navigation/DrawerNavigator";

export default function App() {
  return (
    <Provider store={store}>
      <NavigationContainer>
        <DrawerNavigator />
      </NavigationContainer>
    </Provider>
  );
}
```

`Provider` makes the store (and therefore the RTK Query cache) available to every screen.

---

## 11. Drawer navigation

`src/navigation/DrawerNavigator.tsx`

```tsx
import React from "react";
import { createDrawerNavigator } from "@react-navigation/drawer";
import HomeScreen from "../screens/HomeScreen";
import FeaturesScreen from "../screens/FeaturesScreen";
import FeatureFormScreen from "../screens/FeatureFormScreen";

// Each screen name -> the params it accepts
export type DrawerParamList = {
  Home: undefined;
  Features: undefined;
  FeatureForm: { featureId?: string } | undefined; // featureId present => edit mode
};

const Drawer = createDrawerNavigator<DrawerParamList>();

export default function DrawerNavigator() {
  return (
    <Drawer.Navigator initialRouteName="Home">
      <Drawer.Screen name="Home" component={HomeScreen} />
      <Drawer.Screen name="Features" component={FeaturesScreen} />
      <Drawer.Screen
        name="FeatureForm"
        component={FeatureFormScreen}
        options={{ title: "Add / Edit Feature" }}
      />
    </Drawer.Navigator>
  );
}
```

Typing the params with `DrawerParamList` means TypeScript will stop you from navigating to a screen that does not exist or passing wrong params.

---

## 12. Home screen

This screen shows how **one cache serves many screens**. It uses the same `useGetFeaturesQuery` as the Features screen, so no duplicate network call is made.

`src/screens/HomeScreen.tsx`

```tsx
import React from "react";
import { ActivityIndicator, Button, StyleSheet, Text, View } from "react-native";
import type { DrawerScreenProps } from "@react-navigation/drawer";
import type { DrawerParamList } from "../navigation/DrawerNavigator";
import { useGetFeaturesQuery } from "../services/featuresApi";

type Props = DrawerScreenProps<DrawerParamList, "Home">;

export default function HomeScreen({ navigation }: Props) {
  // selectFromResult: subscribe to only what you need.
  // This component re-renders only when `count` or `isLoading` changes.
  const { count, isLoading } = useGetFeaturesQuery(undefined, {
    selectFromResult: ({ data, isLoading }) => ({
      count: data?.length ?? 0,
      isLoading,
    }),
  });

  return (
    <View style={styles.container}>
      <Text style={styles.title}>Welcome 👋</Text>
      {isLoading ? (
        <ActivityIndicator size="large" />
      ) : (
        <Text style={styles.subtitle}>You have {count} feature(s).</Text>
      )}
      <Button title="View Features" onPress={() => navigation.navigate("Features")} />
    </View>
  );
}

const styles = StyleSheet.create({
  container: { flex: 1, alignItems: "center", justifyContent: "center", gap: 12, padding: 24 },
  title: { fontSize: 28, fontWeight: "bold" },
  subtitle: { fontSize: 16, color: "#555" },
});
```

Note `useGetFeaturesQuery(undefined, {...})`: the first argument is the query argument (none here), the second is options.

---

## 13. Features screen

`src/components/FeatureCard.tsx`

```tsx
import React from "react";
import { Button, Image, StyleSheet, Text, View } from "react-native";
import type { Feature } from "../schemas/feature";

type Props = {
  feature: Feature;
  onEdit: (id: string) => void;
  onDelete: (id: string) => void;
};

export default function FeatureCard({ feature, onEdit, onDelete }: Props) {
  return (
    <View style={styles.card}>
      <Image source={{ uri: feature.image }} style={styles.image} />
      <Text style={styles.title}>{feature.title}</Text>
      <Text style={styles.description}>{feature.description}</Text>
      <View style={styles.row}>
        <Button title="Edit" onPress={() => onEdit(feature.featureId)} />
        <Button title="Delete" color="#c0392b" onPress={() => onDelete(feature.featureId)} />
      </View>
    </View>
  );
}

const styles = StyleSheet.create({
  card: { backgroundColor: "#fff", borderRadius: 12, padding: 12, marginBottom: 12, elevation: 2 },
  image: { width: "100%", height: 160, borderRadius: 8, backgroundColor: "#eee" },
  title: { fontSize: 18, fontWeight: "600", marginTop: 8 },
  description: { color: "#555", marginVertical: 4 },
  row: { flexDirection: "row", justifyContent: "flex-end", gap: 8 },
});
```

`src/screens/FeaturesScreen.tsx`

```tsx
import React from "react";
import { ActivityIndicator, Alert, Button, FlatList, StyleSheet, Text, View } from "react-native";
import type { DrawerScreenProps } from "@react-navigation/drawer";
import type { DrawerParamList } from "../navigation/DrawerNavigator";
import FeatureCard from "../components/FeatureCard";
import { useDeleteFeatureMutation, useGetFeaturesQuery } from "../services/featuresApi";
import { getErrorMessage } from "../utils/getErrorMessage";

type Props = DrawerScreenProps<DrawerParamList, "Features">;

export default function FeaturesScreen({ navigation }: Props) {
  // QUERY: runs automatically when the screen mounts
  const { data, isLoading, isFetching, isError, error, refetch } = useGetFeaturesQuery();

  // MUTATION: returns [triggerFunction, resultObject]
  const [deleteFeature] = useDeleteFeatureMutation();

  const confirmDelete = (id: string) => {
    Alert.alert("Delete feature", "This cannot be undone.", [
      { text: "Cancel", style: "cancel" },
      {
        text: "Delete",
        style: "destructive",
        onPress: async () => {
          try {
            await deleteFeature(id).unwrap(); // unwrap() => throws on error, so try/catch works
            // No manual refresh needed: tags refetch the list automatically
          } catch (e) {
            Alert.alert("Error", getErrorMessage(e));
          }
        },
      },
    ]);
  };

  if (isLoading) return <ActivityIndicator style={{ flex: 1 }} size="large" />;

  if (isError) {
    return (
      <View style={styles.center}>
        <Text style={styles.error}>{getErrorMessage(error)}</Text>
        <Button title="Try again" onPress={refetch} />
      </View>
    );
  }

  return (
    <View style={styles.container}>
      <Button title="➕ Add feature" onPress={() => navigation.navigate("FeatureForm")} />
      <FlatList
        data={data}
        keyExtractor={(item) => item.featureId}
        contentContainerStyle={{ paddingVertical: 12 }}
        refreshing={isFetching}          // pull-to-refresh spinner
        onRefresh={refetch}
        ListEmptyComponent={<Text style={styles.empty}>No features yet.</Text>}
        renderItem={({ item }) => (
          <FeatureCard
            feature={item}
            onEdit={(id) => navigation.navigate("FeatureForm", { featureId: id })}
            onDelete={confirmDelete}
          />
        )}
      />
    </View>
  );
}

const styles = StyleSheet.create({
  container: { flex: 1, padding: 12, backgroundColor: "#f4f4f6" },
  center: { flex: 1, alignItems: "center", justifyContent: "center", gap: 12 },
  error: { color: "#c0392b", fontSize: 16 },
  empty: { textAlign: "center", marginTop: 40, color: "#777" },
});
```

**Lessons in this screen**

- `isLoading` (first load) vs `isFetching` (any request): spinner on first load, pull-to-refresh indicator afterwards.
- `mutation.unwrap()` turns the result into a normal promise, so you can use `try/catch` and `await`.
- After `deleteFeature`, the list updates by itself because of `invalidatesTags`.

---

## 14. Feature form screen

This screen handles **add and edit** in one component, using React Hook Form + Zod + the image picker.

`src/screens/FeatureFormScreen.tsx`

```tsx
import React, { useEffect } from "react";
import {
  ActivityIndicator, Alert, Button, Image, ScrollView, StyleSheet, Text, TextInput, View,
} from "react-native";
import { Controller, useForm } from "react-hook-form";
import { zodResolver } from "@hookform/resolvers/zod";
import * as ImagePicker from "expo-image-picker";
import type { DrawerScreenProps } from "@react-navigation/drawer";
import type { DrawerParamList } from "../navigation/DrawerNavigator";
import { featureFormSchema, FeatureFormValues } from "../schemas/feature";
import {
  useAddFeatureMutation,
  useGetFeatureByIdQuery,
  useUpdateFeatureMutation,
} from "../services/featuresApi";
import { getErrorMessage } from "../utils/getErrorMessage";

type Props = DrawerScreenProps<DrawerParamList, "FeatureForm">;

const EMPTY: FeatureFormValues = { title: "", description: "", image: "" };

export default function FeatureFormScreen({ route, navigation }: Props) {
  const featureId = route.params?.featureId;
  const isEdit = Boolean(featureId);

  // In edit mode, load the existing feature. `skip` prevents the request in add mode.
  const { data: existing, isFetching: loadingExisting } = useGetFeatureByIdQuery(featureId ?? "", {
    skip: !isEdit,
  });

  const [addFeature, { isLoading: isAdding }] = useAddFeatureMutation();
  const [updateFeature, { isLoading: isUpdating }] = useUpdateFeatureMutation();

  const {
    control,
    handleSubmit,
    reset,
    setValue,
    watch,
    formState: { errors },
  } = useForm<FeatureFormValues>({
    resolver: zodResolver(featureFormSchema),
    defaultValues: EMPTY,
  });

  // Drawer screens stay mounted, so we must reset the form when the mode or data changes
  useEffect(() => {
    if (isEdit && existing) {
      reset({ title: existing.title, description: existing.description, image: existing.image });
    } else if (!isEdit) {
      reset(EMPTY);
    }
  }, [isEdit, existing, reset]);

  const image = watch("image");

  const pickImage = async () => {
    const permission = await ImagePicker.requestMediaLibraryPermissionsAsync();
    if (!permission.granted) {
      Alert.alert("Permission needed", "Please allow photo access.");
      return;
    }
    const result = await ImagePicker.launchImageLibraryAsync({
      mediaTypes: ["images"],
      allowsEditing: true,
      quality: 0.7, // compress: smaller upload, smaller database
    });
    if (!result.canceled) {
      setValue("image", result.assets[0].uri, { shouldValidate: true });
    }
  };

  const onSubmit = async (values: FeatureFormValues) => {
    // multipart/form-data body
    const form = new FormData();
    form.append("title", values.title);
    form.append("description", values.description);

    // Only upload an image if the user picked a NEW one (local file, not an http url)
    if (!values.image.startsWith("http")) {
      form.append("image", {
        uri: values.image,
        name: "feature.jpg",
        type: "image/jpeg",
      } as unknown as Blob); // React Native's FormData accepts this shape
    }

    try {
      if (isEdit && featureId) {
        await updateFeature({ id: featureId, body: form }).unwrap();
      } else {
        await addFeature(form).unwrap();
      }
      reset(EMPTY);
      navigation.navigate("Features");
    } catch (e) {
      Alert.alert("Could not save", getErrorMessage(e));
    }
  };

  if (isEdit && loadingExisting && !existing) return <ActivityIndicator style={{ flex: 1 }} size="large" />;

  const saving = isAdding || isUpdating;

  return (
    <ScrollView contentContainerStyle={styles.container} keyboardShouldPersistTaps="handled">
      <Text style={styles.heading}>{isEdit ? "Edit feature" : "New feature"}</Text>

      <Text style={styles.label}>Title</Text>
      <Controller
        control={control}
        name="title"
        render={({ field: { onChange, onBlur, value } }) => (
          <TextInput style={styles.input} value={value} onChangeText={onChange} onBlur={onBlur} placeholder="Feature title" />
        )}
      />
      {errors.title && <Text style={styles.error}>{errors.title.message}</Text>}

      <Text style={styles.label}>Description</Text>
      <Controller
        control={control}
        name="description"
        render={({ field: { onChange, onBlur, value } }) => (
          <TextInput
            style={[styles.input, { height: 100, textAlignVertical: "top" }]}
            value={value}
            onChangeText={onChange}
            onBlur={onBlur}
            placeholder="Describe the feature"
            multiline
          />
        )}
      />
      {errors.description && <Text style={styles.error}>{errors.description.message}</Text>}

      <Text style={styles.label}>Image</Text>
      {image ? <Image source={{ uri: image }} style={styles.preview} /> : null}
      <Button title={image ? "Change image" : "Choose image"} onPress={pickImage} />
      {errors.image && <Text style={styles.error}>{errors.image.message}</Text>}

      <View style={{ marginTop: 24 }}>
        <Button
          title={saving ? "Saving..." : isEdit ? "Update" : "Create"}
          onPress={handleSubmit(onSubmit)}
          disabled={saving}
        />
      </View>
    </ScrollView>
  );
}

const styles = StyleSheet.create({
  container: { padding: 16, gap: 6 },
  heading: { fontSize: 22, fontWeight: "bold", marginBottom: 8 },
  label: { fontWeight: "600", marginTop: 10 },
  input: { borderWidth: 1, borderColor: "#ccc", borderRadius: 8, padding: 10, backgroundColor: "#fff" },
  error: { color: "#c0392b", marginTop: 2 },
  preview: { width: "100%", height: 180, borderRadius: 8, marginVertical: 8, backgroundColor: "#eee" },
});
```

**Lessons in this screen**

| Topic | Where |
|---|---|
| Zod schema connected to React Hook Form | `resolver: zodResolver(featureFormSchema)` |
| React Native inputs need `Controller` | They are not HTML inputs, so you cannot use `register` directly |
| Form values typed from the schema | `useForm<FeatureFormValues>` |
| Conditional queries | `skip: !isEdit` |
| Two mutations in one screen | `addFeature`, `updateFeature` |
| Per-mutation loading flag | `{ isLoading: isAdding }` |
| Error text shown per field | `errors.title?.message` |

---

## 15. Saving images in PostgreSQL

You have **four** realistic options.

| Option | How | Pros | Cons | Use when |
|---|---|---|---|---|
| **A. `BYTEA` column** (used in this guide) | Bytes in a table column | One backup; transactional; simple | Bigger DB; slower for many large files | Learning, small apps, small images (under a few MB) |
| **B. Files on disk + path in DB** | Save file in a folder; store path/filename in the table | Fast; DB stays small | Backup two places; need a unique filename strategy | Most small and medium production apps |
| **C. Cloud storage (S3, Cloudinary, Firebase) + URL in DB** | Upload to cloud; store URL | Scales; CDN-ready | Extra service and cost | Real production apps |
| **D. Base64 text in JSON** | Encode image as text in JSON | No multipart code | **~33% bigger**; slow; heavy on memory | Tiny icons only |

### How option A works in this project (end to end)

```
1. User picks image         → expo-image-picker returns a local file uri
2. App builds FormData      → append('image', { uri, name, type })
3. Axios sends multipart    → POST /api/features
4. Servlet reads the Part   → part.getInputStream().readAllBytes()
5. DAO stores bytes         → ps.setBytes(4, bytes)  (BYTEA)
6. List endpoint returns    → image: "http://host:8080/featureapp/api/features/{id}/image?v=..."
7. <Image source={{uri}}/>  → phone calls the image endpoint, servlet streams bytes
```

Good practices:

- **Compress on the phone** (`quality: 0.7`, or resize with `expo-image-manipulator`).
- **Limit size on the server** (`@MultipartConfig(maxFileSize=...)`, already done).
- **Check the content type** on the server (`startsWith("image/")`, already done).
- **Never select `image_data` in list queries.** Only the image endpoint reads it.
- **Use the `?v=` version** in the URL so edited images are not shown from an old cache.

### Switching to option B (files on disk)

Replace the `BYTEA` columns with a single `image_path VARCHAR(255)`. In the servlet:

```java
String fileName = UUID.randomUUID() + ".jpg";
java.nio.file.Path target = java.nio.file.Paths.get("C:/featureapp-uploads", fileName);
java.nio.file.Files.createDirectories(target.getParent());
part.write(target.toString());       // or Files.copy(part.getInputStream(), target)
// store fileName in the database
```

Then stream the file from `doGet` the same way as the bytes. Your React Native code does **not change at all**. That is the benefit of the image URL design.

---

## 16. Run and test

1. Start PostgreSQL.
2. Run the servlet in IntelliJ. Verify with curl (step 3.8).
3. Find your PC's LAN IP (`ipconfig`) and put it in `.env`.
4. Allow port **8080** through Windows Firewall (first time only, or the phone cannot reach your PC).
5. Start Expo:

```bash
npx expo start -c
```

6. Scan the QR code with Expo Go.

**Test checklist**

- [ ] Home shows `0 feature(s)`
- [ ] Add a feature with an image → returns to the list → it appears (tag invalidation)
- [ ] Pull down on the list → refresh spinner
- [ ] Edit title only → image remains
- [ ] Edit with a new image → new image appears (the `?v=` cache buster)
- [ ] Delete → disappears
- [ ] Stop Tomcat → open Features → error message + **Try again** works after restart
- [ ] Submit the empty form → Zod error messages show under each field

---

## 17. Advanced topics

### 17.1 Optimistic updates (instant UI, rollback on failure)

Add to `deleteFeature`:

```ts
deleteFeature: builder.mutation<void, string>({
  query: (id) => ({ url: `/features/${id}`, method: "DELETE" }),
  async onQueryStarted(id, { dispatch, queryFulfilled }) {
    // 1) Instantly remove from the cached list
    const patch = dispatch(
      featuresApi.util.updateQueryData("getFeatures", undefined, (draft) => {
        const i = draft.findIndex((f) => f.featureId === id);
        if (i !== -1) draft.splice(i, 1);
      })
    );
    // 2) If the server fails, undo
    try {
      await queryFulfilled;
    } catch {
      patch.undo();
    }
  },
  invalidatesTags: (_r, _e, id) => [{ type: "Feature", id }],
}),
```

The user sees the item vanish immediately. If the request fails, it comes back.

### 17.2 Cache and refetch options

```ts
useGetFeaturesQuery(undefined, {
  pollingInterval: 30000,            // refetch every 30s
  refetchOnMountOrArgChange: true,   // always refetch when the screen mounts
  refetchOnReconnect: true,          // refetch when internet returns (needs setupListeners)
  skip: false,                       // true = do not run
});
```

On the endpoint: `keepUnusedDataFor: 120` keeps cache for 120 seconds after the last component stops using it (default is 60).

> `refetchOnFocus` is based on browser focus events. In React Native it does nothing unless you wire `AppState` yourself with the `setupListeners` custom callback. For screen focus, use React Navigation's `useFocusEffect` and call `refetch()`.

### 17.3 Lazy queries (run on demand, for example search)

```ts
const [trigger, { data, isFetching }] = useLazyGetFeatureByIdQuery();
<Button title="Load" onPress={() => trigger("some-id")} />
```

### 17.4 Authentication with Axios interceptors

```ts
// axiosInstance.ts
import * as SecureStore from "expo-secure-store"; // npx expo install expo-secure-store

api.interceptors.request.use(async (config) => {
  const token = await SecureStore.getItemAsync("token");
  if (token) config.headers.Authorization = `Bearer ${token}`;
  return config;
});

api.interceptors.response.use(
  (res) => res,
  (error) => {
    if (error.response?.status === 401) {
      // clear token, dispatch logout, navigate to Login
    }
    return Promise.reject(error);
  }
);
```

On the servlet side, add a `Filter` that checks the `Authorization` header (for example a JWT) before the servlet runs.

### 17.5 Infinite scroll (pagination)

Servlet: support `?page=0&size=10` with `LIMIT ? OFFSET ?`. RTK Query endpoint:

```ts
getFeaturesPage: builder.query<Feature[], number>({
  query: (page) => ({ url: "/features", params: { page, size: 10 } }),
  // all pages share ONE cache entry:
  serializeQueryArgs: ({ endpointName }) => endpointName,
  merge: (cache, incoming, { arg }) => {
    if (arg === 0) return incoming;      // first page replaces cache
    cache.push(...incoming);             // next pages append
  },
  forceRefetch: ({ currentArg, previousArg }) => currentArg !== previousArg,
}),
```

In the component: keep `const [page, setPage] = useState(0)` and set `onEndReached={() => setPage(p => p + 1)}` on the `FlatList`.

### 17.6 Persisting the cache offline

Use `redux-persist` with `@react-native-async-storage/async-storage` to save the store. Persist the `featuresApi` slice so the list appears immediately on the next app start, then refreshes in the background.

### 17.7 Code splitting with `injectEndpoints`

For large apps, keep one empty base API and add endpoints per feature file:

```ts
// baseApi.ts
export const baseApi = createApi({ reducerPath: "api", baseQuery: axiosBaseQuery(), tagTypes: ["Feature", "User"], endpoints: () => ({}) });

// featuresApi.ts
export const featuresApi = baseApi.injectEndpoints({ endpoints: (builder) => ({ /* ... */ }) });
```

### 17.8 Upload progress

RTK Query does not expose progress events. For a progress bar, call `api.post(..., { onUploadProgress })` directly with Axios for that one upload, then call `dispatch(featuresApi.util.invalidateTags([{ type: "Feature", id: "LIST" }]))` when it finishes.

### 17.9 Backend hardening

| Topic | What to do |
|---|---|
| Connection pooling | Use HikariCP instead of `DriverManager` |
| Secrets | Move DB password out of source code (environment variable or `context.xml`) |
| CORS | Replace `*` with your real web origin |
| Validation | Repeat the Zod rules on the server (never trust the client) |
| HTTPS | Use HTTPS in production. Android release builds block plain HTTP by default |
| Errors | Return consistent `{ "message": "..." }` JSON (already done) |

### 17.10 HTTP in release builds

Expo Go allows plain `http://` during development. For a **development build or production APK**, plain HTTP needs explicit permission, for example with `expo-build-properties`:

```json
["expo-build-properties", { "android": { "usesCleartextTraffic": true } }]
```

Better: use HTTPS in production.

### 17.11 Using Expo Router instead of React Navigation

If you create the project with the default Expo Router template, the drawer is a folder-based layout:

```tsx
// app/_layout.tsx
import { Drawer } from "expo-router/drawer";
import { GestureHandlerRootView } from "react-native-gesture-handler";
import { Provider } from "react-redux";
import { store } from "../src/store/store";

export default function Layout() {
  return (
    <Provider store={store}>
      <GestureHandlerRootView style={{ flex: 1 }}>
        <Drawer>
          <Drawer.Screen name="index" options={{ title: "Home" }} />
          <Drawer.Screen name="features" options={{ title: "Features" }} />
        </Drawer>
      </GestureHandlerRootView>
    </Provider>
  );
}
```

Everything in the RTK Query, Axios, Zod and React Hook Form sections stays the same.

### 17.12 Testing

- Mock the network with **MSW** (Mock Service Worker) and test screens with `@testing-library/react-native`.
- Test the servlet with JUnit, or keep using curl or Postman collections.

---

## 18. Troubleshooting

| Symptom | Likely cause | Fix |
|---|---|---|
| `Network Error` on phone | Using `localhost` | Use PC LAN IP in `.env`; restart with `-c` |
| `Network Error` on Android emulator | Wrong host | Use `10.0.2.2` |
| Works in curl, not on phone | Firewall | Allow port 8080 in Windows Firewall; same Wi-Fi |
| `.env` change ignored | Metro cache | `npx expo start -c` |
| Upload returns 500 or part is `null` | Missing `@MultipartConfig`, or `Content-Type` forced to JSON | Add annotation; remove global JSON header |
| Upload fails with 400 "Only image files" | MIME type missing | Keep `type: "image/jpeg"` in the FormData file object |
| Image not updating after edit | Image cached | Keep the `?v=` version in the URL |
| Drawer crashes on start | Missing gesture handler / reanimated setup | Re-run the `npx expo install` command; add `import "react-native-gesture-handler"` at the top of `App.tsx`; restart with `-c` |
| `404` from Tomcat | Wrong context path | Check the application context (`/featureapp`) matches `.env` |
| `ClassNotFoundException: javax.servlet...` | Tomcat 9 vs 10 mismatch | Tomcat 10+ = `jakarta.*`; Tomcat 9 = `javax.*` |
| `No suitable driver` | PostgreSQL driver missing from the WAR | Make sure the dependency is **not** `provided` |
| List never refreshes after add | Tag mismatch | `providesTags` and `invalidatesTags` must use the same `type` and `id` (`"LIST"`) |
| Form shows nothing when editing | Drawer screen stayed mounted | Keep the `useEffect` with `reset(...)` |
| Zod error "Invalid input" on list | Server JSON keys differ from schema | Compare actual JSON in curl with `featureSchema` |

---

## 19. Cheat sheet and exercises

### Cheat sheet

```ts
// Query (read)
const { data, isLoading, isFetching, isError, error, refetch } = useGetXQuery(arg, options);

// Mutation (write)
const [doIt, { isLoading, isSuccess, error, reset }] = useDoItMutation();
await doIt(arg).unwrap();

// Tags
providesTags:    (result, error, arg) => [{ type: "Feature", id }]
invalidatesTags: (result, error, arg) => [{ type: "Feature", id: "LIST" }]

// Manual cache control
dispatch(api.util.updateQueryData("getFeatures", undefined, (draft) => { /* mutate */ }));
dispatch(api.util.invalidateTags([{ type: "Feature", id: "LIST" }]));
dispatch(api.util.resetApiState());

// Options
skip, pollingInterval, refetchOnMountOrArgChange, selectFromResult
```

### Learning path

| Step | Goal | Done when you can |
|---|---|---|
| 1 | Backend works | Create and list features with curl |
| 2 | Axios + base query | Explain why the base query returns `{data}` or `{error}` |
| 3 | Queries | Show the list with loading and error states |
| 4 | Mutations + tags | Add and delete without writing any refetch code |
| 5 | Zod + RHF | Show validation errors on the form |
| 6 | Image upload | Upload, display, replace an image |
| 7 | Advanced | Optimistic delete, pagination, token interceptor |

### Practice exercises

1. **Search box:** add a `TextInput` on the Features screen and filter the list on the client. Then change it to a server search with `?q=` and a query argument.
2. **Feature detail screen:** add a drawer screen that uses `useGetFeatureByIdQuery` and shows a large image.
3. **Optimistic delete:** implement 17.1 and test it by stopping the server.
4. **Image size check:** in Zod or in the picker handler, reject images larger than 3 MB.
5. **Pagination:** implement 17.5 end to end (servlet `LIMIT/OFFSET` plus infinite scroll).
6. **Login:** add a `login` mutation, store the token in SecureStore, and protect the servlet with a filter.
7. **Switch storage:** change from `BYTEA` to files on disk (15, option B) without changing any React Native code.

---

*End of guide.*
