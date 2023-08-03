If you have any problem doing a migration, please open an issue [here](https://github.com/guilhermeg2k/anilib/issues)

# 0.8 -> 0.9
On the version 0.9 the major change was the subtitle engine that before was using the native HTML5 wich supports webvtt to a custom engine that supports the .ass format  (˵ ͡° ͜ʖ ͡°˵).

Thus what you need todo is delete all subtitle entries on the database, you can do that on the prisma studio by running
```sh
npm run db-studio
```
then going to subtitles table and deleting everything.

You may also want to delete vtt files if you still have the mkv files from the episodes and want a more accurate ass subtitle.

If you let the vtt file it will generate the ass file from the vtt, but if you delete it will try to get from the original mkv file (If it has).  

Keep in mind that mp4 can't hold subtitles so if you deleted the original file anilib can't extract the subtitle from the converted mp4 (so don't delete from thoose that you don't have the mkv anymore)

There is a node script to help deleting vtt files from folders: 

```js
const fs = require('fs');
const path = require('path');

function deleteVttFiles(directoryPaths) {
  directoryPaths.forEach((directoryPath) => {
    fs.readdir(directoryPath, (err, files) => {
      if (err) {
        console.error(`Error reading directory "${directoryPath}":`, err);
        return;
      }

      files.forEach((file) => {
        const filePath = path.join(directoryPath, file);

        fs.stat(filePath, (err, stats) => {
          if (err) {
            console.error('Error getting file stats:', err);
            return;
          }

          if (stats.isDirectory()) {
            deleteVttFiles([filePath]); // Recursively delete in subdirectory
          } else if (path.extname(filePath) === '.vtt') {
            fs.unlink(filePath, (err) => {
              if (err) {
                console.error('Error deleting file:', err);
              } else {
                console.log('Deleted:', filePath);
              }
            });
          }
        });
      });
    });
  });
}

// Usage example:
const directoryPaths = [
  '/home/user/Videos/Animes/Oshi no Ko',
  '/home/user/Videos/Animes/JJK',
];

deleteVttFiles(directoryPaths);
```

# < 0.7 -> 0.8
- Update your repository
```sh
git pull
```

- Install new dependecies and build
  - Make sure that your build folder it's empty or doesn't exists yet
```sh
npm run install
npm run build
```

- Generate new SQLITE DB
```sh
npm run db-migrate
npm run db-seed
```

- From 0.7 to 0.8 file organanization has changed (its not a breaking change but it will create a lot of duplicated files)
- So you can run some node scripts to avoid it
  - Rename preview to previews: 
    - You should run this script changing `mainDirectory` variable for each directory on your library (that you added by the settings modal)
 
```js
const fs = require('fs');
const path = require('path');

function renamePreviewDirectories(dir) {
  const files = fs.readdirSync(dir);

  for (const file of files) {
    const filePath = path.join(dir, file);
    const stats = fs.statSync(filePath);

    if (stats.isDirectory()) {
      if (file === 'preview') {
        const newFilePath = path.join(dir, 'previews');
        fs.renameSync(filePath, newFilePath);
        console.log(`Renamed ${filePath} to ${newFilePath}`);
      } else {
        renamePreviewDirectories(filePath);
      }
    }
  }
}

const mainDirectory = '/path/to/main/directory';
renamePreviewDirectories(mainDirectory);
```

  - Move vtt files to subtitle folder
     - You should run this script changing `mainDirectory` variable for each directory on your library (that you added by the settings modal)
```js
const fs = require('fs');
const path = require('path');

function moveVttFilesToSubtitlesFolder(dir) {
  const files = fs.readdirSync(dir);

  for (const file of files) {
    const filePath = path.join(dir, file);
    const stats = fs.statSync(filePath);

    if (stats.isDirectory()) {
      moveVttFilesToSubtitlesFolder(filePath);
    } else if (path.extname(file) === '.vtt') {
      const subtitlesDir = path.join(dir, 'subtitles');
      if (!fs.existsSync(subtitlesDir)) {
        fs.mkdirSync(subtitlesDir);
        console.log(`Created ${subtitlesDir}`);
      }

      const newFilePath = path.join(subtitlesDir, file);
      fs.renameSync(filePath, newFilePath);
      console.log(`Moved ${filePath} to ${newFilePath}`);
    }
  }
}

const mainDirectory = '/path/to/main/directory';
moveVttFilesToSubtitlesFolder(mainDirectory);
```

  - Rename episode cover files
    - You should run this script changing `mainDirectory` variable for each directory on your library (that you added by the settings modal)
```js
const fs = require('fs');
const path = require('path');

function renameEpisodeCover(dir) {
  const files = fs.readdirSync(dir);

  for (const file of files) {
    const filePath = path.join(dir, file);
    const stats = fs.statSync(filePath);

    if (stats.isDirectory()) {
      const jpgFileName = path.join(filePath, `${path.basename(filePath)}.jpg`);
      if (fs.existsSync(jpgFileName)) {
        const newFilePath = path.join(filePath, 'episode_cover.jpg');
        fs.renameSync(jpgFileName, newFilePath);
        console.log(`Renamed ${jpgFileName} to ${newFilePath}`);
      }
      renameEpisodeCover(filePath);
    }
  }
}

const mainDirectory = '/path/to/main/directory';
renameEpisodeCover(mainDirectory);
```

- Move converted Files
 - You should run this script changing `mainFolder` variable for each directory on your library (that you added by the settings modal)

```js
const fs = require('fs');
const path = require('path');

const mainFolder = '/path/to/main/directory';

const movedFiles = [];

function moveFiles(sourceDir) {
  fs.readdirSync(sourceDir, { withFileTypes: true }).forEach((entry) => {
    const sourcePath = path.join(sourceDir, entry.name);
  if (entry.isFile() && path.extname(entry.name) === '.mp4') {
      const parentDir = path.dirname(sourceDir);
      const newEntryName = entry.name.replace('.mp4', '[reencoded].mp4');
      const destPath = path.join(parentDir, newEntryName);
      fs.renameSync(sourcePath, destPath);
      movedFiles.push(destPath);
    }
  });
}

fs.readdirSync(mainFolder, { withFileTypes: true }).forEach((entry) => {
  if (entry.isDirectory()) {
    const subfolder = path.join(mainFolder, entry.name);
    fs.readdirSync(subfolder, { withFileTypes: true }).forEach((subentry) => {
      if (subentry.isDirectory()) {
        const kFolder = path.join(subfolder, subentry.name);
        moveFiles(kFolder);
      }
    });
  }
});

console.log(movedFiles.join('\n'));
console.log(`Successfully moved ${movedFiles.length} files.`);
```




