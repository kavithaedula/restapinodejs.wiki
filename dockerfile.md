```javascript

# use a node base image
FROM registry.grangeinsurance.com:5000/grange_images/node:10.4.0-onbuild AS buildstep

# set maintainer
LABEL maintainer "xyz.com"

WORKDIR /usr/src/app
COPY package.json .
RUN JOBS=MAX npm install --production --unsafe-perm && npm cache verify && rm -rf /tmp/*

# This is our runtime container that will end up running the application
FROM registry.grangeinsurance.com:5000/grange_images/node:10.4.0-alpine-tini

WORKDIR /usr/src/app

# Copy our node_modules into our deployable container context.
COPY --from=buildstep /usr/src/app/node_modules node_modules
COPY . .

RUN chown -R node:node /usr/src/app
USER node

EXPOSE 3000
EXPOSE 3001
# set a health check
HEALTHCHECK --interval=5s \
             --timeout=5s \
             CMD curl -f http://127.0.0.1:3000 || exit 1

# Launch our App.
CMD ["/sbin/tini", "node", "server/server.js"]


