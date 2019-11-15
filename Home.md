package baiTapGK;

import java.io.BufferedWriter;
import java.io.File;
import java.io.FileWriter;
import java.io.IOException;
import java.time.LocalDate;
import java.util.ArrayList;
import java.util.Collections;
public class deskTop {
	int dem =0;
	static ArrayList<product> listProducts = new ArrayList<product>();
	static ArrayList<order> listOrders = new ArrayList<order>();
	public void nhapProduct() {
		int id = vaidation.autoID(listProducts);
		System.out.println("Name Product: ");
		String n =  vaidation.checkInputString();
		System.out.println("Price Product");
		double g = vaidation.checkInputDouble();
		product pr = new product(n ,id ,g); 
		listProducts.add(pr);
	}
	public static void ViewProduct() {
		/*for(product pr: listProducts) {
			System.out.println(pr);
		}*/
		System.out.printf("%-15s%-20s%-15s\n", "id", "name", "price");
		for (product p : listProducts) {
			System.out.printf("%-15s%-20s%-15s\n", p.getId(), p.getName(), p.getPrice());
		}
	}
	public void viewOrder() {
		for(order o : listOrders) {
			System.out.println(o);
		}
	}
	public void searchProduct() {
		System.out.print("Enter Product Id: ");
		int id = vaidation.checkInputInt();
		for (product pr :  listProducts) {
			if (id==(pr.getId())) {
				System.out.println(pr);
				dem++;
			}
		}
		if(dem==0){
			System.out.println("Not Exist!");
		}
	}
	public void searchOrder() {
		System.out.print("Enter Order Id: ");
		int id = vaidation.checkInputInt();
		for (order p :  listOrders) {
			if (id ==(p.getId())) {
				System.out.println(p);
				dem++;
			}
		}
		if(dem == 0) {
			System.out.println("Not Exist!");
		}
	}
	public void searchCustomerId() {
		System.out.print("Nhâp Id Customer: ");
		int id = vaidation.checkInputInt();
		for (order p :  listOrders) {
			if (id==(p.getId())) {
				System.out.println(p);
			}
			else {
				System.out.println("Not Exist!");
			}
		}
	}
	public void upDateProduct() {
		System.out.print("Nhập Name Product: ");
		String name = vaidation.checkInputString();
		for(product pr : listProducts) {
			boolean container = pr.getName().contains(name);
			if(container == true) {
				System.out.print("New Price Product : ");
				double Gia = vaidation.checkInputDouble();
				pr.setPrice(Gia);
				dem++;
			}
		}
		if(dem == 0){
			System.out.println("Not Exist!");
		}
	}
	private static LocalDate now() {	
		return java.time.LocalDate.now(); 
	}
	public void createNewOrder() {
		int id =vaidation.autoIdOrder(listOrders);
		System.out.println("Enter customer Name:");
		String name = vaidation.checkInputString();
		LocalDate date = now();
		System.out.println("Enter customer address:");
		String address = vaidation.checkInputString();       
		int cID = vaidation.autoIdCustomerId(listOrders);
		order o = new order(name, date, id, address, cID);
		while (true) {
			deskTop.ViewProduct();
			System.out.println("Enter product ID:");
			int pID = vaidation.checkInputInt();
			product p = vaidation.checkProductID(listProducts, pID);
			if (p == null) {
				System.out.println("\r\n Sản phẩm không tồn tại ");
			} else {
				o.getListProducts().add(p);
			}
			System.out.println("\r\n Bạn có muốn Tiếp Tục mua sắm không(Y/N)");
			if (!vaidation.checkYN()) {
				break;
			}
		}
		listOrders.add(o);
		System.out.println("Thêm thành Công");
	}
	public void sortProductById() {
		Collections.sort(listProducts);
		for(product list :  listProducts) {
			System.out.println(list.toString());
		}
	}
	private void SaveToFile() {
		System.out.println("Nhập Order");
		int id = vaidation.checkInputInt();
		for(order o : listOrders) {
			if(id == (o.getId())) {
				File file = new File("order.dat");
				if (file.exists()) {
					if (file.delete()) {
						System.out.println("File is exists, system deleted old file");
					}
				}
				try (BufferedWriter bfw = new BufferedWriter(new FileWriter(file))) {
					for (order order : listOrders) {
						bfw.write("Customer Id = " + order.getCld());
						bfw.newLine();

						bfw.write("Date = " + order.getDate().toString());
						bfw.newLine();

						bfw.write("name = " + order.getName());
						bfw.newLine();

						bfw.write("id = " + order.getId());
						bfw.newLine();

						bfw.write("address = " + order.getAdr());
						bfw.newLine();

						bfw.write("list product shopping");
						bfw.newLine();
						for (product product : listProducts) {
							bfw.write(product.getId() + " - " + product.getName() + " - " + product.getPrice());
							bfw.newLine();
						}
					}
					System.out.println("Save Thành Công");
				} catch (IOException e) {
					e.printStackTrace();
				}
				dem++;
			}
			if(dem == 0) {
				System.out.println("No exits!");
			}
		}

	}
	public static void main(String [] args) {
		deskTop dt = new deskTop();
		do {
			System.out.println("1: Add  new product");
			System.out.println("2: Update price product");
			System.out.println("3: List all products in the Store");
			System.out.println("4: List all Order ");
			System.out.println("5: Create a new Order");
			System.out.println("6: Print information of an Order ID");
			System.out.println("7: Sort all products ");
			System.out.println("8: Print information of all Orders by a specific customer ID");
			System.out.println("9: Export information of a specific Order ID to text file");
			System.out.println("0: Exit");
			System.out.print("Click select: ");
			int chon = vaidation.checkInputInt();
			switch (chon) {
			case 1:
				dt.nhapProduct();
				break;
			case 2:
				dt.upDateProduct();
				break;
			case 3:
				deskTop.ViewProduct();
				break;
			case 4:
				dt.viewOrder();
				break;
			case 5:
				dt.createNewOrder();
				break;
			case 6:
				dt.searchOrder();
				break;
			case 7:
				dt.sortProductById();
				break;
			case 8:
				dt.searchCustomerId();
				break;
			case 9:
				dt.SaveToFile();
				break;
			case 0:
				System.exit(0);
				break;
			}
		}
		while(true);
	}
}
