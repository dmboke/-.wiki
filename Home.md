	private static void deleteFile(File file) {
		if (file.exists()) {// 判断文件是否存在
			if (file.isDirectory()) {// 否则如果它是一个目录
				File[] files = file.listFiles();// 声明目录下所有的文件 files[];
				for (int i = 0; i < files.length; i++) {// 遍历目录下所有的文件
					deleteFile(files[i]);// 把每个文件用这个方法进行迭代
				}
			}
			file.delete();// 删除文件
			System.out.println("文件及所有子目录与子文件夹删除成功。");
		} else {
			System.out.println("所删除的文件不存在");
		}
	}