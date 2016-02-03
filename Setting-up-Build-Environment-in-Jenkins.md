*Note:* this is only relevant if you want to do automatic testing and deployment with Jenkins. You don't need this for regular deployment or a development setup. It's **optional**.

Install the following programs:<br>
1) jenkins (with plugins: git)<br>
2) maven 3.3.3<br>
3) jdk 8<br>
4) git<br>

For frontend build install:<br>
5) npm<br>
6) nodejs<br>

Execute the following commands:<br>
7) `npm install -g jspm bower jspm-bower-endpoint`<br>
8) run the following command as a prebuild jenkins step: `jspm registry create bower jspm-bower-endpoint`<br>

Note: our jenkins jobs are executed in folder: `/var/lib/jenkins/jobs/...`

### Development Guidelines
* [Building with maven](wiki/Building-with-Maven)
* [Logging](wiki/Logging)